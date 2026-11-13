_Content below in Splunk Query Language, unless otherwise specified._
  
  
## Windows Monitoring
**Count child processes by powershell (to look for actions done in powershell)**
```
source="wineventlog:microsoft-windows-sysmon/operational" AND EventCode=1
| where like(lower(ParentImage), "%\\powershell.exe")
| stats count as Executions values(CommandLine) as Commands by ComputerName Image
| sort Executions asc
```

**Count child processes by cmd (to look for actions done in cmd)**
```
source="wineventlog:microsoft-windows-sysmon/operational" AND EventCode=1
| where like(lower(ParentImage), "%\\cmd.exe")
| stats count as Executions values(CommandLine) as Commands by ComputerName Image
| sort Executions asc
```

**Count child processes by pwsh (to look for actions done in powershell version 7)**
```
source="wineventlog:microsoft-windows-sysmon/operational" AND EventCode=1
| where like(lower(ParentImage), "%\\pwsh.exe")
| stats count as Executions values(CommandLine) as Commands by ComputerName Image
| sort Executions asc
```

**Monitor new files created (_going to be super noisy, may need further filtering on file extension_)**
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" AND EventCode=11
|table _time, ComputerName, Image, TargetFilename
```

**Extract SHA256 from Hashes field in Sysmon logs and see where it's uniquely executing (excluding Windows folder)**
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" AND EventCode=1 AND Image!="C:\\Windows\\*"
| rex field=Hashes "SHA256=(?<SHA256>[A-Fa-f0-9]{64})"
| eval Time=strftime(_time, "%Y-%m-%d %H:%M:%S")
| stats values(Time) as Time values(ComputerName) as ComputerName dc(ComputerName) as UniqueMachines values(Image) as ProcessName by SHA256
| where UniqueMachines < 4
```

**Extract SHA256 from Hashes field in Sysmon logs, count how many times its been executed, check if its only on a low number of machines, and show more info**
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
| where UniqueComputers < 3
```

**Check which process accessed lsass.exe to look for mimikatz/process dumping (_AI generated, untested_)**
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" AND EventCode=10 
| where match(lower(TargetImage),"lsass[.]exe$") 
| stats count as accesses values(GrantedAccess) as permissions by ComputerName SourceImage TargetImage 
| sort -accesses
```

**Check Remote Execution & Lateral Movement (_AI generated, untested, looks oddly specific_)**
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1 
| where match(lower(ParentImage),"(wmiprvse|wsmprovhost|psexesvc)[.]exe$") AND match(lower(Image),"(cmd|powershell|pwsh|rundll32)[.]exe$") 
| table _time ComputerName User ParentImage Image CommandLine
```

**Check for mass copy, archiving and shadow copy execution (_AI generated, untested_)**
```
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1 
| where match(lower(Image),"(robocopy|rclone|7z|rar|vssadmin|diskshadow|wbadmin)[.]exe$") 
| table _time ComputerName User ParentImage Image CommandLine
```


  
  
## Web Monitoring
**Monitor w3wp.exe process spawning child processes**
```
source="wineventlog:microsoft-windows-sysmon/operational" AND EventCode=1
| where like(lower(ParentImage), "%\\w3wp.exe")
| stats count as Executions values(CommandLine) as Commands by ComputerName ParentImage Image
| sort -Executions
```