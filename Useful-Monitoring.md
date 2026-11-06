## Content below in Splunk query language, unless otherwise specified.
  
  
**Monitor w3wp.exe process spawning child processes**
```
source="wineventlog:microsoft-windows-sysmon/operational" AND EventCode=1
| where like(lower(ParentImage), "%\\w3wp.exe")
| eval ChildProcess=lower(mvindex(split(Image, "\\"), -1))
| where ChildProcess IN ("cmd.exe", "powershell.exe", "pwsh.exe", "cscript.exe", "wscript.exe", "mshta.exe", "rundll32.exe", "certutil.exe", "bitsadmin.exe")
| table _time ComputerName User ParentCommandLine ParentImage Image CommandLine
```

