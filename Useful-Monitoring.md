_Content below in Splunk Query Language, unless otherwise specified._
  
  
## Initial Access
**Monitor w3wp.exe process spawning child processes**
- Focused on IIS services
- RCE in w3wp.exe!
- If found, need to find newly written .aspx file on filesystem with sysmon EventCode=11
```
source="wineventlog:microsoft-windows-sysmon/operational" AND EventCode=1
| where like(lower(ParentImage), "%\\w3wp.exe")
| stats count as Executions values(CommandLine) as Commands by ComputerName ParentImage Image
| sort -Executions
```
  
  
**Monitor WordPress Brute Force Login**
- Focused on WordPress
- _AI generated, untested_
```
index=webserver source="/var/log/apache2/*access.log*" 
| eval src=coalesce(clientip,client_ip), path=lower(coalesce(uri,uri_path,request_uri)) 
| where match(path,"^/(wp-login[.]php|xmlrpc[.]php)") AND method="POST" 
| stats count as attempts by src 
| where attempts>=3 
| sort -attempts
```
  
  
**Monitor for access to PHP URLs in WordPress site**
- Focused on WordPress
- Look for unusual PHP access, indicator of accessing PHP webshell
- _AI generated, untested, may be noisy_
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
  
  
## Execution
**Count child processes by powershell**
- Focused on Windows
- To look for actions done via powershell
```
source="wineventlog:microsoft-windows-sysmon/operational" AND EventCode=1
| where like(lower(ParentImage), "%\\powershell.exe")
| stats count as Executions values(CommandLine) as Commands by ComputerName Image
| sort Executions asc
```
  
  
**Count child processes by cmd**
- Focused on Windows
- To look for actions done via cmd
```
source="wineventlog:microsoft-windows-sysmon/operational" AND EventCode=1
| where like(lower(ParentImage), "%\\cmd.exe")
| stats count as Executions values(CommandLine) as Commands by ComputerName Image
| sort Executions asc
```
  

**Count child processes by pwsh**
- Focused on Windows
- To look for actions done in powershell version 7
```
source="wineventlog:microsoft-windows-sysmon/operational" AND EventCode=1
| where like(lower(ParentImage), "%\\pwsh.exe")
| stats count as Executions values(CommandLine) as Commands by ComputerName Image
| sort Executions asc
```


**Look for uniquely executed processes**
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

**Look for low no. of process execution**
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

## Persistence
- Add in stuff for LNK file, Schtask, Service, Registry
- And Linux persistence too

## Privilege Escalation
- Look for Domain Admin user login
- Look for Local Admin user login
- Look for root usage

## Defense Impairment
- Disable SEP
- Disable Syslog
- Disable Sysmon
  
  
## Credential Access
**Check which process accessed lsass.exe to look for mimikatz/process dumping**
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" AND EventCode=10 
| where match(lower(TargetImage),"lsass[.]exe$") 
| stats count as accesses values(GrantedAccess) as permissions by ComputerName SourceImage TargetImage 
| sort -accesses
```
  
  
## Discovery

  
## Lateral Movement
**Check Remote Execution & Lateral Movement**
- _AI generated, untested, looks oddly specific_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1 
| where match(lower(ParentImage),"(wmiprvse|wsmprovhost|psexesvc)[.]exe$") AND match(lower(Image),"(cmd|powershell|pwsh|rundll32)[.]exe$") 
| table _time ComputerName User ParentImage Image CommandLine
```

**Monitor Failed Windows logons by source IP**
- Look for brute force or password sprays
index=windows EventCode=4625
| eval SourceIP=coalesce(IpAddress,Source_Network_Address)
| where isnotnull(SourceIP) AND SourceIP!="-" AND SourceIP!="127.0.0.1"
| stats count as Failures dc(TargetUserName) as UniqueAccounts
        values(TargetUserName) as Accounts by SourceIP
| sort -Failures

**Monitor Successful Network & RDP Logons**
- Look for lateral movement
index=windows EventCode=4624 (LogonType=3 OR LogonType=10)
| eval SourceIP=coalesce(IpAddress,Source_Network_Address)
| stats count as Logons
        values(TargetUserName) as Accounts
        values(SourceIP) as SourceIPs
        by ComputerName LogonType
| sort -Logons
  
  
## Collection
**Check for mass copy, archiving and shadow copy execution**
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1 
| where match(lower(Image),"(copy|xcopy|robocopy|rclone|7z|rar|vssadmin|diskshadow|wbadmin)[.]exe$") 
| table _time ComputerName User ParentImage Image CommandLine
```

  
## Command and Control
**Monitor new files created**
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

## Impact

