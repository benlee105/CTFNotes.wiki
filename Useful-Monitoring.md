## Preamble and Useful Links
1. Content below in Splunk Query Language, unless otherwise specified.  
2. Sysmon EventCodes can be found [here](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) 
  
  
## Initial Access

### Monitor w3wp.exe process spawning child processes
- Focused on IIS services to look for RCE or webshell activity
- If found, need to find newly written .aspx file on filesystem with sysmon EventCode=11
```
source="wineventlog:microsoft-windows-sysmon/operational" AND EventCode=1
| where like(lower(ParentImage), "%\\w3wp.exe")
| stats count as Executions values(CommandLine) as Commands by ComputerName ParentImage Image
| sort -Executions
```
  
  
### Monitor WordPress Brute Force Login
- Focused on WordPress
- _AI generated, untested, index or log source may be different_
```
index=webserver source="/var/log/apache2/*access.log*" 
| eval src=coalesce(clientip,client_ip), path=lower(coalesce(uri,uri_path,request_uri)) 
| where match(path,"^/(wp-login[.]php|xmlrpc[.]php)") AND method="POST" 
| stats count as attempts by src 
| where attempts>=3 
| sort -attempts
```
  
  
### Monitor for access to PHP URLs in WordPress site
- Focused on WordPress
- Look for unusual PHP access, indicator of accessing PHP webshell
- _AI generated, untested, may be noisy, index or log source may be different_
```
index=webserver source="/var/log/apache2/*access.log*"
| eval src=coalesce(clientip,client_ip)
| eval path=lower(coalesce(uri,uri_path,request_uri))
| where match(path,"(?i)[.]php([/?]|$)")
| where NOT match(path,"(?i)^/(index|wp-login|wp-cron|xmlrpc)[.]php([/?]|$)")
| where NOT match(path,"(?i)^/wp-admin/(admin-ajax|admin-post)[.]php([/?]|$)")
| stats count as requests values(path) as paths by src
| sort -requests
```
  
### Monitor for access to PHP URLs in WordPress site
- Look for access to webshell
- _AI generated, untested, index or log source may be different_
```
index=reverseproxy 
| eval src=coalesce(clientip,src_ip,remote_addr), path=coalesce(uri,uri_path,request_uri), code=tonumber(coalesce(status,status_code)) 
| where code=403 OR code=404 
| stats count as hits dc(path) as unique_paths by src 
| where hits>=20 
| sort -hits
```

### Monitor for phishing attachments
- _AI generated, untested, index or log source may be different_
```
index=email
| eval attachment=lower(coalesce(attachment_name,filename,attachment)) 
| where match(attachment,"[.](exe|scr|js|jse|vbs|vbe|hta|lnk|iso|img|zip|rar|7z)$") 
| table _time sender recipient subject attachment verdict
```

### Monitor mass email spam
- _AI generated, untested, index or log source may be incorrect_
```
index=email 
| eval snd=lower(coalesce(sender,mail_from)), rcpt=lower(coalesce(recipient,rcpt_to)) 
| stats count as messages dc(rcpt) as recipients by snd 
| where recipients>=15 
| sort -recipients
```

### Monitor for SSH into Linux server
- _AI generated, untested, index or log source may be incorrect_
```
index=linux source="/var/log/auth.log*" "sshd" ("Accepted" OR "Failed" OR "Invalid user")
| rex field=_raw "from (?<src_ip>\d{1,3}(?:\.\d{1,3}){3})"
| table _time host src_ip _raw
| sort -_time
```

### Monitor for SSH to Fortigate device
- _AI generated, untested, index or log source may be incorrect_
- Log ID 0100032001 means Successful Admin login, 0100032002 means Failed Admin Login
- Sourced from https://community.fortinet.com/fortigate-3/technical-tip-how-to-track-login-and-logout-of-specific-admin-access-201856
```
index=fortigate (logid="0100032001" OR logid="0100032002")
| where method="ssh"
| table _time devname srcip dstip user status msg
| sort -_time
```
  
## Execution

### Count child processes by powershell
- Focused on Windows
- To look for actions done via powershell
```
source="wineventlog:microsoft-windows-sysmon/operational" AND EventCode=1
| where like(lower(ParentImage), "%\\powershell.exe")
| stats count as Executions values(CommandLine) as Commands by ComputerName Image
| sort Executions asc
```
  
  
### Count child processes by cmd
- Focused on Windows
- To look for actions done via cmd
```
source="wineventlog:microsoft-windows-sysmon/operational" AND EventCode=1
| where like(lower(ParentImage), "%\\cmd.exe")
| stats count as Executions values(CommandLine) as Commands by ComputerName Image
| sort Executions asc
```
  

### Count child processes by pwsh
- Focused on Windows
- To look for actions done in PowerShell version 7
```
source="wineventlog:microsoft-windows-sysmon/operational" AND EventCode=1
| where like(lower(ParentImage), "%\\pwsh.exe")
| stats count as Executions values(CommandLine) as Commands by ComputerName Image
| sort Executions asc
```

### Look for processes executed on less than 4 machines
- Focused on Windows
- Caveat - Excludes C:\Windows & Program Files folder
- May be noisy
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" AND EventCode=1 
AND Image!="C:\\Windows\\*"
AND Image!="C:\\Program Files\\*"
AND Image!="C:\\Program Files (x86)\\*"
| rex field=Hashes "SHA256=(?<SHA256>[A-Fa-f0-9]{64})"
| eval Time=strftime(_time, "%Y-%m-%d %H:%M:%S")
| stats values(Time) as Time values(ComputerName) as ComputerName dc(ComputerName) as UniqueMachines values(Image) as ProcessName by SHA256
| where UniqueMachines < 4
```

### Look for low no. of process execution
- Extract SHA256 from Hashes field in Sysmon logs
- Then count how many times process has been executed
- Then check if its only seen on less than 4 machines 
- Lastly, show more info
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" AND EventCode=1
| rex field=Hashes "SHA256=(?<SHA256>[A-Fa-f0-9]{64})"
| stats count as TotalEvents
dc(ComputerName) as UniqueComputers
values(ComputerName) as Computers
values(User) as UserName
values(ParentImage) as ParentProcess
values(Image) as ProcessName
values(CommandLine) as CommandLine
by SHA256
| sort UniqueComputers asc
| sort TotalEvents asc
| where UniqueComputers < 4
```

### Suspicious PowerShell command execution
- Looks for encoded commands & downloads
- _AI generated, untested_
```
source="wineventlog:microsoft-windows-sysmon/operational" EventCode=1 
| where match(lower(Image),"(powershell|pwsh)[.]exe$") AND match(lower(CommandLine),"(encodedcommand| -enc |frombase64string|downloadstring|invoke-webrequest|iwr )") 
| table _time ComputerName User ParentImage CommandLine
```

### Sus files created in WSUSContent folder
- Monitor unexpected scripts created in WSUScontent folder
- Unconfirmed if attacker controlled WSUS server can push out content via this method
- _AI generated, untested_
```
source="wineventlog:microsoft-windows-sysmon/operational" host=WSUS* EventCode=11 
| where like(lower(TargetFilename),"%wsuscontent%") AND match(lower(TargetFilename),"[.](ps1|bat|cmd|aspx|vbs|hta)$") 
| table _time ComputerName Image TargetFilename
```

## Persistence
- Add in stuff for LNK file, Schtask, Service, Registry
- And Linux persistence too

### WMI Event Filter Persistence
- Monitor for WMI event filter persitence
- _AI generated, may be noisy_
```
source="wineventlog:microsoft-windows-sysmon/operational" (EventCode=19 OR EventCode=20 OR EventCode=21) 
| table _time ComputerName EventCode Name Query Destination User
```

### New/Modified Admin in Fortigate Device
- _AI generated, untested_
- Based on [Source_1](https://community.fortinet.com/fortigate-3/technical-tip-difference-between-logid-0100044547-and-logid-0100044546-which-are-generated-when-configuration-is-changed-in-the-fortigate-203472) and [Source_2](https://community.fortinet.com/fortigate-3/technical-tip-who-created-a-system-administrator-user-and-when-it-has-been-created-201540?utm_source=chatgpt.com)
```
index=fortigate type=event subtype=system
| where logid="0100044547"
| where cfgpath="system.admin"
| where action IN ("Add","Edit","Delete")
| table _time devname user ui action cfgobj cfgattr msg
| sort -_time
```

## Privilege Escalation
- Look for Domain Admin user login
- Look for Local Admin user login
- Look for root usage

## Defense Impairment
- Disable SEP
- Disable Syslog
- Disable Sysmon
  
  
## Credential Access

### LSASS Process Access
- Identify processes accessing LSASS, potentially indicating credential dumping
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" AND EventCode=10 
| where match(lower(TargetImage),"lsass[.]exe$") 
| stats count as accesses values(GrantedAccess) as permissions by ComputerName SourceImage TargetImage 
| sort -accesses
```
  
  
## Discovery
- Look for high amount of ports accessed from single host
  
## Lateral Movement
- Need to add in lateral movement methods from Hunt Evil poster

### Check Remote Execution & Lateral Movement
- _AI generated, untested, looks oddly specific_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1 
| where match(lower(ParentImage),"(wmiprvse|wsmprovhost|psexesvc)[.]exe$") AND match(lower(Image),"(cmd|powershell|pwsh|rundll32)[.]exe$") 
| table _time ComputerName User ParentImage Image CommandLine
```

### Monitor Failed Windows logons by source IP
- Look for brute force or password sprays
index=windows EventCode=4625
| eval SourceIP=coalesce(IpAddress,Source_Network_Address)
| where isnotnull(SourceIP) AND SourceIP!="-" AND SourceIP!="127.0.0.1"
| stats count as Failures dc(TargetUserName) as UniqueAccounts
        values(TargetUserName) as Accounts by SourceIP
| sort -Failures
  
  
### Monitor Successful Network & RDP Logons
- Look for lateral movement
index=windows EventCode=4624 (LogonType=3 OR LogonType=10)
| eval SourceIP=coalesce(IpAddress,Source_Network_Address)
| stats count as Logons
        values(TargetUserName) as Accounts
        values(SourceIP) as SourceIPs
        by ComputerName LogonType
| sort -Logons
  
  
## Collection

### Check for mass copy, archiving and shadow copy execution
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1 
| where match(lower(Image),"(copy|xcopy|robocopy|rclone|7z|rar|vssadmin|diskshadow|wbadmin)[.]exe$") 
| table _time ComputerName User ParentImage Image CommandLine
```

  
## Command and Control

### Monitor new files created
- Add or remove file extensions as required
- (?i) means case-insensitive matching.
- \. means match a literal dot.
- $ means search at the end of TargetFilename
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" AND EventCode=11
| where match(TargetFilename, "(?i)\.(exe|zip|rar|7z|php|phtml|asp|aspx|ashx|.ps1|.bat)$")
| table _time ComputerName Image TargetFilename
```


## Exfiltration
- Look for large size traffic

## Impact
- Look for a lot of txt files created
- Look for host with sudden increase in file renames based on Sysmon
- Look for KMS server config changes
