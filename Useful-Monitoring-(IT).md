## Preamble and Useful Links
1. Content below in Splunk Query Language, unless otherwise specified.  
2. Sysmon EventCodes can be found [here](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) 
3. SANS [Hunt Evil Poster](https://github.com/deepanshusood/SANS-Posters/blob/main/44.%20Hunt%20Evil.pdf) for tips on malicious behaviour in Windows
4. SANS [Network Forensics Poster](https://github.com/deepanshusood/SANS-Posters/blob/main/36.%20Network%20Forensics%20Poster.pdf) for tips on ELK, Arkime & suspicious behaviour in network traffic
5. SANS [Linux Intrusion Discovery Cheatsheet](https://github.com/deepanshusood/SANS-Posters/blob/main/61.%20Intrusion%20Discovery%20Cheat%20Sheet%20for%20Linux.pdf) for a quick review on what attackers target on Linux systems
  

## Sample Incident Tracker to use
| Activity ID | Activity Date | Activity Time | Query Used | Log Source | IT or OT | Observations |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | YYYY-MM-DD | HH:MM:SS | Link to Query | IIS Logs | IT | Observed w3wp.exe spawning cmd.exe and running commands |


## Initial Access & Foothold
  
### Exchange/Email - Monitor mass email spam
- _AI generated, untested, index or log source may be incorrect_
```
index=email 
| eval snd=lower(coalesce(sender,mail_from)), rcpt=lower(coalesce(recipient,rcpt_to)) 
| stats count as messages dc(rcpt) as recipients by snd 
| where recipients>=15 
| sort -recipients
```
  
### Exchange/Email - Monitor for phishing attachments
- _AI generated, untested, index or log source may be different_
```
index=email
| eval attachment=lower(coalesce(attachment_name,filename,attachment)) 
| where match(attachment,"[.](exe|scr|js|jse|vbs|vbe|hta|lnk|iso|img|zip|rar|7z|ps1|bat)$") 
| table _time sender recipient subject attachment verdict
```
  
### Windows - Monitor new files created
- Add or remove file extensions as required
- (?i) means case-insensitive matching.
- \. means match a literal dot.
- $ means search at the end of TargetFilename
- Note that this widget will be noisy! Will be super important in later stages (Lateral Movement, Collection e.g.)
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" AND EventCode=11
AND TargetFilename!="C:\\Windows\\*"
AND TargetFilename!="C:\\Program Files\\*"
AND TargetFilename!="C:\\Program Files (x86)\\*"
| where match(TargetFilename, "(?i)\.(exe|scr|js|jse|vbs|vbe|hta|lnk|iso|img|zip|rar|7z|ps1|bat|php|phtml|asp|aspx|ashx)$")
| table _time ComputerName Image TargetFilename
```
  
### Windows - Suspicious PowerShell command execution
- Looks for encoded commands & downloads
- _AI generated, untested_
```
source="wineventlog:microsoft-windows-sysmon/operational" EventCode=1 
| where match(lower(Image),"(powershell|pwsh)[.]exe$") AND match(lower(CommandLine),"(encodedcommand| -enc |frombase64string|downloadstring|invoke-webrequest|iwr )") 
| table _time ComputerName User ParentImage CommandLine
```
  
### IIS - Monitor for repeated access to IIS URLs
- Look for repeated access to a page, potential indicator of webshell
- _AI generated, untested, index or log source may be different_
```
index=reverseproxy
| eval src=coalesce(clientip,src_ip,remote_addr)
| eval path=lower(coalesce(uri,uri_path,request_uri))
| eval code=tonumber(coalesce(status,status_code))
| where match(path,"(?i)\.(asp|aspx|ashx)([/?]|$)")
| where isnotnull(src)
| stats count as hits
        values(code) as StatusCodes
        by src path
| sort -hits
```
  
### IIS/Windows - Monitor w3wp.exe process spawning child processes
- Focused on IIS services to look for RCE or webshell activity
- If found, need to find newly written .aspx file on filesystem with sysmon EventCode=11
```
source="wineventlog:microsoft-windows-sysmon/operational" AND EventCode=1
| where like(lower(ParentImage), "%\\w3wp.exe")
| stats count as Executions values(CommandLine) as Commands by ComputerName ParentImage Image
| sort -Executions
```
  
### WordPress - Monitor Brute Force Login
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
  
  
### WordPress - Monitor for access to PHP URLs
- Focused on WordPress
- Look for unusually named URLs, or only 1 IP accessing a previously unseen URL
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
  

### WordPress - Monitor for repeated access
- Look for repeated access to a page, potential indicator of webshell
- _AI generated, untested, index or log source may be different_
```
index=reverseproxy
| eval src=coalesce(clientip,src_ip,remote_addr)
| eval path=lower(coalesce(uri,uri_path,request_uri))
| eval code=tonumber(coalesce(status,status_code))
| where match(path,"(?i)\.(php|phtml)([/?]|$)")
| where isnotnull(src)
| stats count as hits
        values(code) as StatusCodes
        by src path
| sort -hits
```
  
### WordPress/Linux - Monitor for SSH into Linux server
- _AI generated, untested, index or log source may be incorrect_
```
index=linux source="/var/log/auth.log*" "sshd" ("Accepted" OR "Failed" OR "Invalid user")
| rex field=_raw "from (?<src_ip>\d{1,3}(?:\.\d{1,3}){3})"
| table _time host src_ip _raw
| sort -_time
```
  
### Fortigate - Monitor for Administrative Login
- _AI generated, untested, index or log source may be incorrect_
- Log ID 0100032001 means Successful Admin login, 0100032002 means Failed Admin Login, 0100032003 means Admin logout
- Checks access via SSH & web management interface login
- Sourced from https://community.fortinet.com/fortigate-3/technical-tip-how-to-track-login-and-logout-of-specific-admin-access-201856
```
index=fortigate (logid="0100032001" OR logid="0100032002" OR logid="0100032003")
| where method IN ("ssh","https")
| table _time devname srcip dstip user method status msg
| sort -_time
```

### Fortigate - Local user creation/modification in Fortigate Device
-_AI generated, untested_
```
index=fortigate type=event subtype=system logid="0100044547"
| where cfgpath="user.local"
| where action IN ("Add","Edit","Delete")
| table _time devname user ui action cfgobj cfgattr msg
| sort -_time
```


### Fortigate - Admin user creation/modification
- _AI generated, untested_
- Based on [Source_1](https://community.fortinet.com/fortigate-3/technical-tip-difference-between-logid-0100044547-and-logid-0100044546-which-are-generated-when-configuration-is-changed-in-the-fortigate-203472) and [Source_2](https://community.fortinet.com/fortigate-3/technical-tip-who-created-a-system-administrator-user-and-when-it-has-been-created-201540?utm_source=chatgpt.com)
```
index=fortigate type=event subtype=system logid="0100044547"
| where cfgpath="system.admin"
| where action IN ("Add","Edit","Delete")
| table _time devname user ui action cfgobj cfgattr msg
| sort -_time
```
  
  
### Fortigate - New/Modified/Deleted Firewall rule
- Allow attacker traffic in
- _AI generated, untested_
```
index=fortigate logid="0100044547"
| where cfgpath="firewall.policy"
| where action IN ("Add","Edit","Delete")
| table _time devname user ui action cfgobj cfgattr msg
| sort -_time
```


### Fortigate - VPN Config changes
- _AI generated, untested_
```
index=fortigate type=event subtype=system
(logid="0100044547" OR logid="0100044546")
| where match(cfgpath,"^(vpn\.ssl\.|vpn\.ipsec\.|user\.group($|\.)|user\.local$|firewall\.policy$)")
| where action IN ("Add","Edit","Delete")
| eval ChangeType=case(
    match(cfgpath,"^vpn\.ssl\."),"SSL VPN",
    match(cfgpath,"^vpn\.ipsec\."),"IPsec VPN",
    match(cfgpath,"^user\.group($|\.)"),"User Group",
    cfgpath="user.local","Local User",
    cfgpath="firewall.policy","Firewall Policy"
)
| table _time devname user ui ChangeType action cfgpath cfgobj cfgattr msg
| sort -_time
```









## Windows Monitoring

### Execution - Suspicious PowerShell command execution
- Looks for encoded commands & downloads
- _AI generated, untested_
```
source="wineventlog:microsoft-windows-sysmon/operational" EventCode=1 
| where match(lower(Image),"(powershell|pwsh)[.]exe$") AND match(lower(CommandLine),"(encodedcommand| -enc |frombase64string|downloadstring|invoke-webrequest|iwr )") 
| table _time ComputerName User ParentImage CommandLine
```

### Execution - Count child processes by powershell
- Focused on Windows
- To look for actions done via powershell
```
source="wineventlog:microsoft-windows-sysmon/operational" AND EventCode=1
| where like(lower(ParentImage), "%\\powershell.exe")
| stats count as Executions values(CommandLine) as Commands by ComputerName Image
| sort Executions asc
```
  
  
### Execution - Count child processes by cmd
- Focused on Windows
- To look for actions done via cmd
```
source="wineventlog:microsoft-windows-sysmon/operational" AND EventCode=1
| where like(lower(ParentImage), "%\\cmd.exe")
| stats count as Executions values(CommandLine) as Commands by ComputerName Image
| sort Executions asc
```
  

### Execution - Count child processes by pwsh
- Focused on Windows
- To look for actions done in PowerShell version 7
```
source="wineventlog:microsoft-windows-sysmon/operational" AND EventCode=1
| where like(lower(ParentImage), "%\\pwsh.exe")
| stats count as Executions values(CommandLine) as Commands by ComputerName Image
| sort Executions asc
```


### Execution - Look for processes executed on less than 4 machines
- Focused on Windows, to find undetected malware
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


### Execution - Look for low no. of process execution
- Focused on Windows to find undetected malware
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
  
### Discovery - Mass Port Scan
- Monitor machines with high amount of ports accessed, indicating Port Scan activity
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=3
| where Protocol="tcp"
| bin _time span=5m
| stats count as Connections
        dc(DestinationIp) as UniqueDestinations
        dc(DestinationPort) as UniquePorts
        values(Image) as Processes
        by _time ComputerName SourceIp
| where UniqueDestinations>=10 OR UniquePorts>=5
| sort -UniqueDestinations
```

### Discovery - One Port, Many Hosts
- Port Scan for one port, many hosts
- Note that doing this through Arkime is the better way
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=3
| where Protocol="tcp"
| bin _time span=5m
| stats count as Connections
        dc(DestinationIp) as UniqueDestinations
        values(DestinationIp) as Destinations
        values(Image) as Processes
        by _time ComputerName SourceIp DestinationPort
| where UniqueDestinations>=10
| sort -UniqueDestinations
```
  
### Discovery - Many Ports, One Host
- Port scan for many ports, One Host
- Note that doing this through Arkime is the better way
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=3
| where Protocol="tcp"
| bin _time span=5m
| stats count as Connections
        dc(DestinationPort) as UniquePorts
        values(DestinationPort) as Ports
        values(Image) as Processes
        by _time ComputerName SourceIp DestinationIp
| where UniquePorts>=10
| sort -UniquePorts
```
  
### Discovery - SMB Share Scanning
- Look for potential SMB share scanning attempts
- _AI generated, untested_
```
source="WinEventLog:Security" EventCode=5140
| eval src=coalesce(IpAddress,SourceAddress,Source_Network_Address)
| eval Share=coalesce(ShareName,Share_Name)
| where isnotnull(src) AND isnotnull(Share)
| eval ServerShare=ComputerName."\\".Share
| bin _time span=5m
| stats count as AccessEvents
        dc(ComputerName) as UniqueServers
        dc(ServerShare) as UniqueShares
        values(ComputerName) as ServerNames
        values(Share) as ShareNames
        values(ServerShare) as ServerShares
        values(SubjectUserName) as Accounts
        by _time src
| where UniqueShares>=5
| table _time src AccessEvents UniqueServers UniqueShares ServerNames ShareNames ServerShares Accounts
| sort -UniqueShares
```

### Persistence - Startup Folder
- Persistence in startup folders
- _AI generated, untested_
- Many variations as we don't know what logs there are
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=11
| where match(TargetFilename,"(?i)\\(Start Menu\\Programs\\Startup|ProgramData\\Microsoft\\Windows\\Start Menu\\Programs\\StartUp)\\")
| table _time ComputerName User Image TargetFilename
| sort -_time
```
  
### Persistence - Registry
- Check common registry persistence paths
- Path will lead to malicious executable or script
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=13
| where match(TargetObject,"(?i)\\(Run|RunOnce|RunOnceEx|Policies\\Explorer\\Run)\\")
| table _time ComputerName User Image TargetObject Details
| sort -_time
```
  
### Persistence - WMI Event Filter
- Monitor for WMI event filter persitence
- _AI generated, untested, may be noisy_
```
source="wineventlog:microsoft-windows-sysmon/operational" (EventCode=19 OR EventCode=20 OR EventCode=21) 
| table _time ComputerName EventCode Name Query Destination User
```
  
### Persistence & Lateral Movement - Services
- Service creation and modification
- _AI generated, untested_
- Event code 7045 for creation, 7040 for modification
```
source="WinEventLog:System" EventCode=7045
| table _time ComputerName ServiceName ServiceFileName ServiceType StartType AccountName
| sort -_time
```
And
```
source="WinEventLog:System" EventCode=7040
| table _time ComputerName ServiceName Message
| sort -_time
```
  
### Persistence & Lateral Movement - Schtask
- Scheduled task modification and creation.
- _AI generated, untested_
```
source="WinEventLog:Security" (EventCode=4698 OR EventCode=4702)
| table _time ComputerName SubjectUserName TaskName TaskContent
| sort -_time
```
Or
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| where match(Image,"(?i)\\schtasks\.exe$")
| where match(CommandLine,"(?i)(/create|/change)")
| table _time ComputerName User ParentImage Image CommandLine
| sort -_time
```
Or
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| where match(Image,"(?i)\\(powershell|pwsh)\.exe$")
| where match(CommandLine,"(?i)\b(Register-ScheduledTask|Set-ScheduledTask|New-ScheduledTask|Unregister-ScheduledTask|Enable-ScheduledTask|Disable-ScheduledTask)\b")
| table _time ComputerName User ParentImage Image CommandLine
| sort -_time
```
Or
```
source="WinEventLog:Microsoft-Windows-PowerShell/Operational" EventCode=4104
| where match(ScriptBlockText,"(?i)\b(Register-ScheduledTask|Set-ScheduledTask|New-ScheduledTask|Unregister-ScheduledTask|Enable-ScheduledTask|Disable-ScheduledTask)\b")
| table _time ComputerName User ScriptBlockText
| sort -_time
```


### Lateral Movement - PSExec & WinRM
- Catches PSExec and WinRM lateral movement methods
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1 
| where match(lower(ParentImage),"(wmiprvse|wsmprovhost|psexesvc)[.]exe$")
| table _time ComputerName User ParentImage Image CommandLine
```


### Lateral Movement - Monitor WinRM traffic 
- Catches machines with WinRM traffic over ports 5985 and 5986
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=3
| where DestinationPort IN (5985,5986)
| table _time ComputerName User Image SourceIp DestinationIp DestinationPort
| sort -_time
```
  
  
### Lateral Movement - Monitor Successful RDP Logons
- Look for lateral movement
- _AI generated, untested_
```
index=windows EventCode=4624 LogonType=10
| eval SourceIP=coalesce(IpAddress,Source_Network_Address)
| stats count as Logons
        values(TargetUserName) as Accounts
        values(SourceIP) as SourceIPs
        by ComputerName LogonType
| sort -Logons
```


### Lateral Movement - Monitor Failed Windows logons by source IP
- Look for brute force or password sprays in network
```
index=windows EventCode=4625
| eval SourceIP=coalesce(IpAddress,Source_Network_Address)
| where isnotnull(SourceIP) AND SourceIP!="-" AND SourceIP!="127.0.0.1"
| stats count as Failures dc(TargetUserName) as UniqueAccounts
        values(TargetUserName) as Accounts by SourceIP
| sort -Failures
```
  
### Lateral Movement - Remote Execution using WMI
- Remote command execution using WMI. Searches for keywords only.
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| where (
    match(Image,"(?i)\\wmic\.exe$")
    AND match(CommandLine,"(?i)/node\s*:")
)
OR (
    match(Image,"(?i)\\(powershell|pwsh)\.exe$")
    AND match(CommandLine,"(?i)\bInvoke-WmiMethod\b")
    AND match(CommandLine,"(?i)-(ComputerName|Computer)\b")
)
| table _time ComputerName User ParentImage Image CommandLine
| sort -_time
```


### Stealth - Sysmon service stopped
- Check for stoppage of Sysmon, indicating attacker covering tracks
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=4
| where match(State,"(?i)stopped")
| table _time ComputerName State Version
| sort -_time
```

  
### Credential Access - LSASS Process Access
- Identify processes accessing LSASS, potentially indicating credential dumping
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" AND EventCode=10 
| where match(lower(TargetImage),"lsass[.]exe$") 
| stats count as accesses values(GrantedAccess) as permissions by ComputerName SourceImage TargetImage 
| sort -accesses
```

### Credential Access - Windows Credential Manager Access
- Identify foes accessing secrets
- _AI generated, untested, may have lots of false positives_
```
source="WinEventLog:Security" EventCode=5379
| table _time ComputerName SubjectUserName TargetName ReadOperation CountOfCredentialsReturned ClientProcessId
| sort -_time
```
AND
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| where (
    match(Image,"(?i)\\vaultcmd\.exe$")
    AND match(CommandLine,"(?i)/(list|listcreds|listproperties)\b")
)
OR (
    match(Image,"(?i)\\cmdkey\.exe$")
    AND match(CommandLine,"(?i)/list\b")
)
OR (
    match(Image,"(?i)\\rundll32\.exe$")
    AND match(CommandLine,"(?i)keymgr\.dll")
)
| table _time ComputerName User ParentImage Image CommandLine
| sort -_time
```
AND (if CredentialManager & SecretManagement module is installed in PowerShell)
```
source="WinEventLog:Microsoft-Windows-PowerShell/Operational" EventCode=4104
| where match(ScriptBlockText,"(?i)(CredEnumerate|CredRead|Get-.*Credential|Get-StoredCredential|Get-VaultCredential|Get-SecretInfo|PasswordVault|CredentialManager)")
| table _time ComputerName ScriptBlockText
| sort -_time
```

### Collection - Check for mass copy, archiving and shadow copy execution
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1 
| where match(lower(Image),"(copy|xcopy|robocopy|rclone|7z|rar|vssadmin|diskshadow|wbadmin)[.]exe$") 
| table _time ComputerName User ParentImage Image CommandLine
```

### Impact - Mass file creation/overwrite
- Detect unusually high file creation or overwrite activity originating from individual processes
- Threshold is set at 30 unique files at the moment, but can be adjusted higher or lower
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=11
| bin _time span=1m
| stats count as FilesCreated
        dc(TargetFilename) as UniqueFiles
        values(Image) as Processes
        by _time ComputerName Image
| where UniqueFiles>=30
| sort -UniqueFiles
```

### Command and Control - Rare IP
- Look for 3 or fewer unique hosts connecting to an IP
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=3 earliest=-5h
| eval Host=coalesce(ComputerName, host)
| where lower(Initiated)="true"
| stats dc(Host) as HostCount
        values(Host) as Hosts
        values(Image) as Processes
        values(DestinationPort) as Ports
        count as Connections
        by DestinationIp
| where HostCount<=3
| sort HostCount -Connections
```

### Command & Control - Processes Connecting to Rare IP
- Check for processes connecting to rare IPs
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=3 earliest=-5h
| eval Host=coalesce(ComputerName, host)
| where lower(Initiated)="true"
| eventstats dc(Host) as HostCount by DestinationIp
| where HostCount<=3
| stats count as Connections
        values(User) as Users
        values(DestinationPort) as Ports
        values(DestinationHostname) as Hostnames
        by DestinationIp HostCount Host Image
| sort HostCount -Connections
```

### Command & Control - Rare Domain
- Look for 
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=22 earliest=-5h
| eval Host=coalesce(ComputerName, host)
| eval Domain=lower(QueryName)
| stats dc(Host) as HostCount
        values(Host) as Hosts
        values(Image) as Processes
        values(QueryResults) as ResolvedIPs
        count as DNSQueries
        by Domain
| where HostCount<=3
| sort HostCount -DNSQueries
```

## SEP Monitoring

### SEP Alerting
- List out SEP malware alerts
- _AI generated, untested_
```
source="WinEventLog:Symantec Endpoint Protection Client" EventCode=51
| table _time ComputerName EventCode Message
| sort -_time
```

### SEP Service Stop commands
- Look for SEP disabled
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| where match(CommandLine,"(?i)(SepMasterService|SmcService|smc\.exe|ccSvcHst\.exe)")
| where match(CommandLine,"(?i)(stop|kill|terminate|disable|shutdown|taskkill)")
| table _time ComputerName User ParentImage Image CommandLine
| sort -_time
```

### SEP Process Terminated
- Look for SEP process terminated
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=5
| where match(Image,"(?i)(ccSvcHst|smc)\.exe$")
| table _time ComputerName Image ProcessGuid ProcessId
| sort -_time
```

### SEP Auto Protect Disabled
- Look for SEP Auto Protection being disabled. Also checks in case its re-enabled again for false positives.
- _AI generated, untested_
```
source="WinEventLog:Symantec Endpoint Protection Client"
(EventCode=23 OR EventCode=24)
| eval ProtectionStatus=case(
    EventCode=23,"Enabled",
    EventCode=24,"Disabled"
)
| table _time ComputerName ProtectionStatus Message
| sort -_time
```

### SEPM Alerting
- Look for SEP alerts from SEPM server
- _AI generated, untested, need to test if we even have logs from SEPM server_
```
index=symantec
| search "Virus" OR "Trojan" OR "Malware" OR "Risk" OR "Quarantined" OR "Infected" OR "Heuristic"
| table _time host severity action signature file_name _raw
| sort -_time
```


## Linux Monitoring

### Initial Access - Monitor for SSH into Unix server
- _AI generated, untested, index or log source may be incorrect_
```
index=ubuntu_hosts source="/var/log/auth.log*" "sshd" ("Accepted" OR "Failed" OR "Invalid user")
| rex field=_raw "from (?<src_ip>\d{1,3}(?:\.\d{1,3}){3})"
| rex field=_raw "(?i)(?:Accepted|Failed)\s+\S+\s+for\s+(?:invalid user\s+)?(?<username>\S+)|Invalid user\s+(?<invalid_username>\S+)"
| eval username=coalesce(username,invalid_username)
| table _time host src_ip username _raw
| sort -_time
```


### Initial Access - SSH Brute Force
- Track brute force SSH attempts
- _AI generated, untested_
```
index=ubuntu_hosts source="/var/log/auth.log*" "Failed password" 
| rex field=_raw "Failed password for (?:invalid user )?(?<user>\S+) from (?<src_ip>\S+)" 
| bin _time span=5m 
| stats count as Failures dc(user) as Users by _time host src_ip 
| where Failures>=10 
| sort -Failures
```

### Initial Access - SSH direct into root
- Track direct SSH into root, unsure if this is common or not
- _AI generated, untested_
```
index=ubuntu_hosts source="/var/log/auth.log*" ("Accepted password for root" OR "Accepted publickey for root" OR "Accepted keyboard-interactive/pam for root") 
| rex field=_raw "from (?<src_ip>\S+)" 
| table _time host src_ip _raw
```

### Persistence - Unix New User
- Tracks creation of new user on Linux machine for persistence
- _AI generated, untested_
```
index=ubuntu_hosts source="/var/log/auth.log*" "new user:" 
| rex field=_raw "name=(?<new_user>[^, ]+)" 
| where isnotnull(new_user) 
| table _time host new_user _raw
```

### Persistence - Unix User Password changed
- Tracks password changes
- _AI generated, untested_
```
index=ubuntu_hosts source="/var/log/auth.log*" 
| where match(_raw,"(?i)(password changed for|password for .* changed|pam_unix(passwd:chauthtok))") 
| table _time host _raw
```

### Persistence - SSH Config changes
- Look for sudo commands targeting SSH authorized keys or server config
- _AI generated, untested_
```
index=ubuntu_hosts source="/var/log/auth.log*" "COMMAND=" 
| where match(lower(_raw),"command=.*(authorized_keys|sshd_config)") 
| table _time host _raw
```

### Persistence - Crontab Modification
- Monitor crontab replacement and deletions
- _AI generated, untested_
```
index=ubuntu_hosts source="/var/log/syslog*" "crontab"
| regex _raw="crontab\[\d+\]:.*(REPLACE|DELETE)"
| table _time host _raw
| sort -_time
```

### Persistence - Suspicious cron executions
- Suspicious cron executions via keywords
- _AI generated, untested_
```
index=linux source="/var/log/syslog*" "CRON" "CMD"
| rex field=_raw "CRON\[\d+\]: \((?<User>[^)]+)\) CMD \((?<Command>.*)\)"
| where match(lower(Command), "(/tmp/|/dev/shm/|curl|wget|base64|bash -c|python -c)")
| table _time host User Command
| sort -_time
```

### Persistence - Bash Shell Startup File Modification
- Look for modification to bash config files
- _AI generated, untested_
```
index=linux source="/var/log/auth.log*" "COMMAND="
| rex field=_raw "COMMAND=(?<Command>.*)"
| where match(lower(Command), "([.]bashrc|[.]profile|/etc/profile|/etc/bash[.]bashrc|/etc/rc[.]local)")
| table _time host Command _raw
| sort -_time
```


### Privilege Escalation - Adding user to privileged groups
- Tracks adding of user to privileged groups
```
index=ubuntu_hosts source="/var/log/auth.log*" (usermod OR gpasswd OR adduser) 
| where match(_raw,"(?i)(add.*to group \|group.*)(sudo\|wheel\|adm)") 
| table _time host _raw
```

## Network Patterns
### Pihole - Rare DNS lookups
- Look for rare DNS lookups from Pihole logs
- _AI generated, untested_
```
source="/var/log/pihole/pihole.log" "query[" earliest=-5h
| rex field=_raw "query\[(?<QueryType>[^\]]+)\] (?<Domain>\S+) from (?<SourceIP>\S+)"
| where isnotnull(Domain) AND isnotnull(SourceIP)
| stats dc(SourceIP) as HostCount
        values(SourceIP) as Hosts
        values(QueryType) as QueryTypes
        count as Queries
        by Domain
| where HostCount<=3
| sort HostCount -Queries
```

### pfsense firewall - Rare destination IPs
- Look for IP address where 3 or lesser hosts are connecting to
- _AI generated, untested_
```
index=pfsense earliest=-5h
| eval SourceIP=coalesce(src,src_ip,srcip)
| eval DestinationIP=coalesce(dst,dst_ip,dest_ip)
| eval DestinationPort=coalesce(dst_port,dstport,DestinationPort)
| eval Protocol=coalesce(proto,protocol)
| where lower(action)="pass"
| where isnotnull(SourceIP) AND isnotnull(DestinationIP)
| eventstats dc(SourceIP) as HostCount by DestinationIP
| where HostCount<=3
| stats count as Connections
        values(DestinationPort) as Ports
        values(Protocol) as Protocols
        by DestinationIP HostCount SourceIP
| sort HostCount -Connections
```

### Checkpoint - Port Scan (1 host to multiple host, multiple ports)
- Check for port scan from 1 host, to multiple destinations, multiple ports
- _AI generated, untested_
```
index=checkpoint earliest=-5h
| eval SourceIP=coalesce(src_ip,src,sourceAddress)
| eval DestinationIP=coalesce(dst_ip,dst,dest_ip)
| eval DestinationPort=tostring(coalesce(dst_port,dstport,dest_port,dport,dpt,destinationPort,svc))
| where lower(action)="accept"
| where isnotnull(SourceIP) AND isnotnull(DestinationIP)
| where match(DestinationPort,"^\d+$")
| stats dc(DestinationIP) as UniqueDestinations dc(DestinationPort) as UniquePorts values(DestinationIP) as DestinationIPs values(DestinationPort) as Ports count as Events by SourceIP
| where UniqueDestinations>=5 AND UniquePorts>=3
| sort -UniqueDestinations
```

### Checkpoint - Port Scan (1 host to 1 host, multiple ports)
- Check for 1 host port scanning another host over multiple ports
```
index=checkpoint earliest=-5h
| eval SourceIP=coalesce(src_ip,src,sourceAddress)
| eval DestinationIP=coalesce(dst_ip,dst,dest_ip)
| eval DestinationPort=tostring(coalesce(dst_port,dstport,dest_port,dport,dpt,destinationPort,svc))
| where lower(action)="accept"
| where isnotnull(SourceIP) AND isnotnull(DestinationIP)
| where match(DestinationPort,"^\d+$")
| stats dc(DestinationPort) as UniquePorts values(DestinationPort) as Ports count as Events by SourceIP DestinationIP
| where UniquePorts>=5
| sort -UniquePorts
```

### Checkpoint - Port Scan (1 host to Multiple hosts, 1 port)
- _AI generated, untested_
```
index=checkpoint earliest=-5h
| eval SourceIP=coalesce(src_ip,src,sourceAddress)
| eval DestinationIP=coalesce(dst_ip,dst,dest_ip)
| eval DestinationPort=tostring(coalesce(dst_port,dstport,dest_port,dport,dpt,destinationPort,svc))
| where lower(action)="accept"
| where isnotnull(SourceIP) AND isnotnull(DestinationIP)
| where match(DestinationPort,"^\d+$")
| stats dc(DestinationIP) as UniqueDestinations dc(DestinationPort) as UniquePorts values(DestinationIP) as DestinationIPs values(DestinationPort) as Ports count as Events by SourceIP
| where UniqueDestinations>=5 AND UniquePorts=1
| sort -UniqueDestinations
```


## AD related
### Lateral Movement - Pass the Hash
- Look for authentication using NTLM password hash, could be a sign of pass the hash
- _AI generated, untested_
```
source="WinEventLog:Security" EventCode=4624
| eval LogonTypeValue=coalesce(LogonType,Logon_Type)
| eval AuthPackage=coalesce(AuthenticationPackageName,Authentication_Package)
| eval src=coalesce(IpAddress,Source_Network_Address)
| eval Account=coalesce(TargetUserName,Account_Name)
| where LogonTypeValue=3 AND lower(AuthPackage)="ntlm"
| where isnotnull(src) AND src!="-" AND src!="127.0.0.1"
| stats count as Logons
        dc(ComputerName) as UniqueTargets
        values(ComputerName) as TargetHosts
        by src Account
| sort -UniqueTargets
```

### Credential Access - DCSync
- Look for DCSync attempts
- _Generated by AI, untested_
```
source="WinEventLog:Security" EventCode=4662
| eval Account=coalesce(SubjectUserName,Account_Name)
| eval Rights=coalesce(Properties,_raw)
| where match(Rights,"(?i)(1131f6aa-9c07-11d1-f79f-00c04fc2dcd2|1131f6ad-9c07-11d1-f79f-00c04fc2dcd2|89e95b76-444d-4c62-991a-0facbeda640c)")
| where AccessMask="0x100" OR Access_Mask="0x100"
| where NOT match(Account,"\$$")
| table _time ComputerName Account ObjectName AccessMask Properties
| sort -_time
```

### Credential Access - Potential Kerberoasting Activity
- Look for potential Kerberoasting activity
- _AI generated, untested_
```
source="WinEventLog:Security" EventCode=4769
| eval Account=coalesce(TargetUserName,Account_Name)
| eval Service=coalesce(ServiceName,Service_Name)
| eval SourceIP=coalesce(IpAddress,Client_Address)
| eval Encryption=lower(coalesce(TicketEncryptionType,Ticket_Encryption_Type))
| eval Result=lower(coalesce(Status,Failure_Code,"0x0"))
| where Result="0x0"
| where isnotnull(Account) AND isnotnull(Service)
| where NOT match(Service,"\$$")
| bin _time span=5m
| stats count as Requests
        dc(Service) as UniqueServices
        values(Service) as Services
        values(Encryption) as EncryptionTypes
        count(eval(Encryption="0x17")) as RC4Requests
        by _time SourceIP Account
| where UniqueServices>=5 OR RC4Requests>=1
| eval DetectionReason=case(
    UniqueServices>=5 AND RC4Requests>=1,"Multiple Services + RC4",
    UniqueServices>=5,"Multiple Services",
    RC4Requests>=1,"RC4 Ticket Request"
)
| table _time SourceIP Account Requests UniqueServices RC4Requests EncryptionTypes Services DetectionReason
| sort -RC4Requests -UniqueServices
```

### Potential NTDS.dit dumping
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| where match(CommandLine,"(?i)(ntds\.dit|ntdsutil|esentutl|vssadmin|diskshadow|invoke-ninjacopy|secretsdump)")
| table _time ComputerName User ParentImage Image CommandLine
| sort -_time
```

### NTDS.dit access via Volume Shadow Copy
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| where (
    match(Image,"(?i)\\(vssadmin|diskshadow|wmic)\.exe$")
    AND match(CommandLine,"(?i)(shadow|shadowcopy)")
)
OR (
    match(CommandLine,"(?i)(ntdsutil|ifm|create\s+full|HarddiskVolumeShadowCopy)")
)
| table _time ComputerName User ParentImage Image CommandLine
| sort -_time
```

## KMS Monitoring
- Look for KMS server config changes, to check for mass disruption


## WSUS Monitoring 
### Sus files created in WSUSContent folder
- Monitor unexpected scripts created in WSUScontent folder
- Unconfirmed if attacker controlled WSUS server can push out content via this method
- _AI generated, untested_
```
source="wineventlog:microsoft-windows-sysmon/operational" host=WSUS* EventCode=11 
| where like(lower(TargetFilename),"%wsuscontent%") AND match(lower(TargetFilename),"[.](ps1|bat|cmd|aspx|vbs|hta)$") 
| table _time ComputerName Image TargetFilename
```

## Experimental or To Do
### Accessing credentials in browser
- Hunt for tools accessing browser credentials. Chromium browsers store creds in database in the path C:\users\<user>\appdata\local\<vendor>\<browser>\User Data\Default\Login Data
- However, we might not have the right telemetry, this might be one of the ways to go
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| where match(CommandLine,"(?i)(SharpDPAPI|SharpChrome|Login Data|Local State|Web Data|logins\.json|key4\.db|CryptUnprotectData|ProtectedData|passwords|cookies|browsercookies)")
| table _time ComputerName User ParentImage Image CommandLine
| sort -_time
```

### USB devices attached to PC
- Hunt for USB devices attached to PC, as a potential initial foothold to launch malware
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" (EventCode=12 OR EventCode=13)
| where match(TargetObject,"(?i)\\(USBSTOR|USB)\\")
| table _time ComputerName EventCode Image TargetObject Details
| sort -_time
```


### Processes Launched from USB
- Identify potential executable launching from D: to Z:
- May not be USB drives, but worth a shot to look
- _AI generated, untested_
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| where match(Image,"(?i)^[D-Z]:\\.*\.(exe|scr|com|pif)$")
| table _time ComputerName User ParentImage Image CommandLine
| sort -_time
```


### Monitor for RCE on Artica Proxy (CVE-2024-2054)
- https://www.exploit-db.com/exploits/52146

### Monitor for RCE on WSUS (CVE-2025-59287)
- https://unit42.paloaltonetworks.com/microsoft-cve-2025-59287/

### Monitor for RCE on A10 Reverse Proxy (CVE-2024-30368/CVE-2024-30369)
- https://support.a10networks.com/support/security_advisory/cve-2024-30368-cve-2024-30369-a10-acos-command-injection-remote-code-execution-privilege-escalation/