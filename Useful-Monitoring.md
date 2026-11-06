## Content below in Splunk query language, unless otherwise specified.
  
  
**Monitor w3wp.exe process spawning child processes**
```
source="wineventlog:microsoft-windows-sysmon/operational" AND EventCode=1
| where like(lower(ParentImage), "%\\w3wp.exe")
| eval ChildProcess=lower(mvindex(split(Image, "\\"), -1))
| where ChildProcess IN ("cmd.exe", "powershell.exe", "pwsh.exe", "cscript.exe", "wscript.exe", "mshta.exe", "rundll32.exe", "certutil.exe", "bitsadmin.exe")
| table _time ComputerName User ParentCommandLine ParentImage Image CommandLine
```

**Count child processes by powershell**
```
source="wineventlog:microsoft-windows-sysmon/operational" AND EventCode=1
| where like(lower(ParentImage), "%\\powershell.exe")
| stats count as Executions values(CommandLine) as Commands by ComputerName Image
| sort Executions asc
```

**Count child processes by cmd**
```
source="wineventlog:microsoft-windows-sysmon/operational" AND EventCode=1
| where like(lower(ParentImage), "%\\cmd.exe")
| stats count as Executions values(CommandLine) as Commands by ComputerName Image
| sort Executions asc
```

**Count child processes by pwsh**
```
source="wineventlog:microsoft-windows-sysmon/operational" AND EventCode=1
| where like(lower(ParentImage), "%\\pwsh.exe")
| stats count as Executions values(CommandLine) as Commands by ComputerName Image
| sort Executions asc
```

**Monitor new files created**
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