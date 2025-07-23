## Alternate Data Streams commands

<table>
<colgroup>
<col style="width: 51%" />
<col style="width: 48%" />
</colgroup>
<thead>
<tr>
<th><strong>Command</strong></th>
<th><strong>Tips</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>dir C:\ /s /r | findstr /e ":$DATA"</td>
<td>Find files with alternate data streams in it</td>
</tr>
<tr>
<td><p>Get-ChildItem C:\ -Recurse -Force -File -ErrorAction
SilentlyContinue |</p>
<p>ForEach-Object { Get-Item -Path $_.FullName -Stream * -ErrorAction
SilentlyContinue } |</p>
<p>Where-Object { $_.Stream -ne '::$DATA' } | ForEach-Object {
"$($_.FileName):$($_.Stream)" } | Out-GridView</p></td>
<td>If really cannot find file with ADS in it, use this method to list
ALL</td>
</tr>
<tr>
<td>dir /s *portion of filename*</td>
<td>Search for file name</td>
</tr>
<tr>
<td><p>notepad filename.txt:Zone.Identifier</p>
<p>Get-Content “filename.txt” -Stream Zone.Identifier</p></td>
<td><p>Read ADS content</p>
<p>Note that Zone.Identifier is an example, it could be a hidden file
instead</p></td>
</tr>
</tbody>
</table>

## 

## File related commands

<table>
<colgroup>
<col style="width: 51%" />
<col style="width: 48%" />
</colgroup>
<thead>
<tr>
<th><strong>Command</strong></th>
<th><strong>Tips</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Get-FileHash</td>
<td>Get file type</td>
</tr>
<tr>
<td>Get-FileHash -Algorithm SHA256 x.exe</td>
<td>Get SHA256 hash of file</td>
</tr>
<tr>
<td>Get-Item</td>
<td>Get file size and permissions of a file</td>
</tr>
<tr>
<td>Get-Content</td>
<td>To get the content of a file</td>
</tr>
<tr>
<td>Remove-Item C:\xx\calcache.exe</td>
<td>Delete a file</td>
</tr>
<tr>
<td>Get-ChildItem C:\xx\calcache.exe</td>
<td>Look for a file.</td>
</tr>
<tr>
<td>Get-ChildItem x.csv | Format-List *</td>
<td>List file metadata in a list</td>
</tr>
<tr>
<td>Dir | Sort-Object CreationTime</td>
<td>Sort content of directory by Creation Time</td>
</tr>
<tr>
<td>Get-ChildItem -Recurse | Select-String "dummy" -List | Select
Path</td>
<td>Search for string “dummy” in files, then return the file path.</td>
</tr>
<tr>
<td>Get-ChildItem -Path "C:\" -Recurse -Filter "filename.extension"
-ErrorAction SilentlyContinue</td>
<td><p>Search for “calc.exe” in C:\</p>
<p>Mix it up with wildcard in filename.extension!</p></td>
</tr>
<tr>
<td>Get-ChildItem -Path "C:\" -Filter "calc.exe" -Recurse -ErrorAction
SilentlyContinue | %{$_.FullName}</td>
<td><p>Search for “calc.exe” in C:\ and return ONLY the filepath.</p>
<p>Mix it up with wildcard in “calc.exe” !</p></td>
</tr>
<tr>
<td>(Get-Content .\strings-discount-calc.txt).Length</td>
<td>Get the length of content in a file</td>
</tr>
<tr>
<td>Get-Content .\strings-discount-calc.txt -First 25</td>
<td>Get only the first 25 lines of a file</td>
</tr>
<tr>
<td>Get-Content .\strings-discount-calc.txt -Tail 25</td>
<td>Get only the last 25 lines of a file</td>
</tr>
<tr>
<td>Get-AuthenticodeSignature</td>
<td>Get the certificate of a file</td>
</tr>
<tr>
<td>Copy-Item -Path x -Destination – y</td>
<td></td>
</tr>
<tr>
<td><p>[string[]]$Lol = Get-Content -Path ‘lol.txt’</p>
<p>$Lol</p></td>
<td>Print out text in a array</td>
</tr>
<tr>
<td>strings.exe -n 10 .\aaa.exe</td>
<td>Sysinternals strings to get words at least 10 characters long</td>
</tr>
<tr>
<td>Compare-Object -ReferenceObject (Get-Content -Path .\before.txt)
-DifferenceObject (Get-Content -Path .\after.txt)</td>
<td>Compare before.txt and after.txt</td>
</tr>
</tbody>
</table>

## Process related commands

<table>
<colgroup>
<col style="width: 51%" />
<col style="width: 48%" />
</colgroup>
<thead>
<tr>
<th><strong>Command</strong></th>
<th><strong>Tips</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Get-Process</td>
<td>List all processes</td>
</tr>
<tr>
<td>Get-Process -Name &lt;name&gt; | Select-Object -Property *</td>
<td>Get all property of a running process</td>
</tr>
<tr>
<td><p>$Proc = Get-Process -Name notepad</p>
<p>$Proc.Kill()</p></td>
<td>Kill everything related to notepad</td>
</tr>
<tr>
<td>Get-Process lsass | Select-Object -Property *</td>
<td>List lsass process and list out all properties</td>
</tr>
<tr>
<td>Get-CimInstance -Class Win32_Process | Where-Object -Property
ProcessId -EQ xxx | Select-Object -Property ParentProcessId</td>
<td>List Process Parent ID of process number xxx</td>
</tr>
<tr>
<td>Get-CimInstance -Class Win32_Process | Where-Object -Property
ProcessId -EQ xxx | Select-Object -ExpandProperty CommandLine</td>
<td>List CommandLine field of process number xxx</td>
</tr>
<tr>
<td>Get-Process | Select-Object -Property Path, Name, Id | Where-Object
-Property Path -Like “*temp*”</td>
<td>Return process where path contains “temp”</td>
</tr>
<tr>
<td>Get-Process | Select-Object -Property Path, Name, Id | Where-Object
-Property Id -eq 9999</td>
<td>Return process info where process ID is 9999</td>
</tr>
<tr>
<td>Get-NetTCPConnection | Select-Object -Property LocalAddress,
LocalPort, State, OwningProcess</td>
<td>OwningProcess = process ID of the process that made the connection
or listening for connection</td>
</tr>
</tbody>
</table>

## Schtask related commands

| **Command** | **Tips** |
|----|----|
| Get-ScheduledTask -Name xxx | Get specific scheduled task |
| Get-ScheduledTask -TaskPath “\UpdateTasks\\” | Get all tasks in UpdateTasks folder |
| Export-ScheduledTask -TaskName “xxx” | Export task details. |

## Networking related commands

<table>
<colgroup>
<col style="width: 51%" />
<col style="width: 48%" />
</colgroup>
<thead>
<tr>
<th><strong>Command</strong></th>
<th><strong>Tips</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Get-NetTCPConnection</td>
<td>Netstat</td>
</tr>
<tr>
<td>Get-NetTCPConnection | select-object
LocalAddress,LocalPort,RemoteAddress,RemotePort,State,CreationTime,OwningProcess,
@{Name="Process";Expression={(Get-Process -Id
$_.OwningProcess).ProcessName}} | Out-GridView</td>
<td><p>Netstat anob into grid view</p>
<p>If don’t want grid view, swap to ft -auto instead</p>
<p>ft -auto for Format-Table</p>
<p>fl for Format-List</p></td>
</tr>
<tr>
<td>Get-NetUDPEndpoint</td>
<td>Netstat but for UDP</td>
</tr>
<tr>
<td>Get-NetUDPEndpoint | select
LocalAddress,LocalPort,CreationTime,OwningProcess,@{Name="Process";Expression={(Get-Process
-Id $_.OwningProcess).ProcessName}} | ft -auto</td>
<td><p>Show netstat for udp and process name + ID</p>
<p>If don’t want to list in command prompt, Out-GridView instead.</p>
<p>Or fl for Format-List</p></td>
</tr>
<tr>
<td>Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddress
(“x.x.x.x”)</td>
<td><p>Set Ethernet interface DNS settings to point to x.x.x.x</p>
<p>Useful for pointing DNS to another VM that’s listening on udp53, to
observe DNS traffic</p></td>
</tr>
<tr>
<td>Add-Content -Path C:\Windows\System32\drivers\etc\hosts -Value
“x.x.x.x www.lol.com”</td>
<td>Add x.x.x.x www.lol.com to hosts file.</td>
</tr>
</tbody>
</table>

## Service related commands

<table>
<colgroup>
<col style="width: 51%" />
<col style="width: 48%" />
</colgroup>
<thead>
<tr>
<th><strong>Command</strong></th>
<th><strong>Tips</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Stop-Service -Name xxx</td>
<td><p>Stop the service xxx.</p>
<p>Needs admin rights though.</p></td>
</tr>
<tr>
<td>sc.exe delete xxx</td>
<td>Delete service named xxx</td>
</tr>
<tr>
<td>Remove-CimInstance:Get-CimInstance -ClassName Win32_Service -Filter
“Name=’xxx’” | Remove-CimInstance</td>
<td>Delete service named xxx</td>
</tr>
<tr>
<td>Unregister-ScheduledTask -TaskName “xxx”</td>
<td>Remove scheduled task xxx</td>
</tr>
<tr>
<td>Get-Service | Measure-Object</td>
<td>Count number of services</td>
</tr>
<tr>
<td>Get-Service | Where-Object -Property Status -like Running</td>
<td>Get running services</td>
</tr>
<tr>
<td>Get-Service | Out-GridView</td>
<td></td>
</tr>
</tbody>
</table>

## Registry related commands

<table>
<colgroup>
<col style="width: 51%" />
<col style="width: 48%" />
</colgroup>
<thead>
<tr>
<th><strong>Command</strong></th>
<th><strong>Tips</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Get-ChildItem HKCU:</td>
<td>List info from HKCU registry</td>
</tr>
<tr>
<td><p>Get-ItemProperty
“HKLM:\Software\Microsoft\Windows\CurrentVersion\Run”</p>
<p>Get-ItemProperty
“HKLM:\Software\Microsoft\Windows\CurrentVersion\RunOnce”</p>
<p>“HKCU:\Software\Microsoft\Windows\CurrentVersion\Run”</p>
<p>“HKCU:\Software\Microsoft\Windows\CurrentVersion\RunOnce”</p></td>
<td>List entries in registry autorun</td>
</tr>
<tr>
<td>Remove-ItemProperty -Path
“HKCU:\Software\Microsoft\Windows\CurrentVersion\Run” -Name
“Calcache”</td>
<td>Remove the key “Calcache” from registry</td>
</tr>
</tbody>
</table>

## 

## User Account Related Commands

<table>
<colgroup>
<col style="width: 51%" />
<col style="width: 48%" />
</colgroup>
<thead>
<tr>
<th><strong>Command</strong></th>
<th><strong>Tips</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>New-LocalUser -Name 'User02' -NoPassword</td>
<td>Create new user.</td>
</tr>
<tr>
<td><p>$Password = Read-Host -AsSecureString</p>
<p>$params = @{</p>
<p>Name = 'User03'</p>
<p>Password = $Password</p>
<p>FullName = 'Third User'</p>
<p>Description = 'Description of this account.'</p>
<p>}</p>
<p>New-LocalUser @params</p></td>
<td>Create new user with a password.</td>
</tr>
<tr>
<td>Remove-LocalUser -Name xxx</td>
<td>Remove user xxx</td>
</tr>
<tr>
<td>$creds = Get-Credential</td>
<td>Get credentials into variable $creds</td>
</tr>
<tr>
<td>Get-LocalGroupMember -Group “Administrators” | Format-Table</td>
<td>List administrators</td>
</tr>
</tbody>
</table>

## Base64 conversion in powershell

\[System.Text.Encoding\]::Unicode.GetString(\[System.Convert\]::FromBase64String(“xxxx”))

## Remote Access Related Commands

<table>
<colgroup>
<col style="width: 51%" />
<col style="width: 48%" />
</colgroup>
<thead>
<tr>
<th><strong>Command</strong></th>
<th><strong>Tips</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>$creds = Get-Credential</td>
<td>Get credentials into variable $creds</td>
</tr>
<tr>
<td>Enter-PsSession -Authentication Basic -Credential $creds
-ComputerName aaa</td>
<td>Remote in to computer aaa</td>
</tr>
<tr>
<td><p>[string[]]$Lol = Get-Content -Path ‘lol.txt’</p>
<p>$Lol</p>
<p>$creds = Get-Credential</p>
<p>Invoke-Command -Authentication Basic -Credential $creds -ComputerName
$Lol -command { } | Format-Table</p></td>
<td><p>Lol.txt contains list of servers, get it into array</p>
<p>$creds contains credentials</p>
<p>Wrapping shell to run commands across multiple servers.</p></td>
</tr>
<tr>
<td><p>[string[]]$Lol = Get-Content -Path ‘lol.txt’</p>
<p>$Lol</p>
<p>$creds = Get-Credential</p>
<p>Invoke-Command -Authentication Basic -Credential $creds -ComputerName
$Lol -command { Get-CimInstance Win32_OperatingSystem | Select-Object
CSName, Caption } | Format-Table</p></td>
<td><p>Lol.txt contains list of servers, get it into array</p>
<p>$creds contains credentials</p>
<p>Invoke-Command across the list of servers</p></td>
</tr>
<tr>
<td><p>[string[]]$Lol = Get-Content -Path ‘lol.txt’</p>
<p>$Lol</p>
<p>$creds = Get-Credential</p>
<p>Invoke-Command -Authentication Basic -Credential $creds -ComputerName
$Lol -command { Get-ChildItem C:\Windows\System32\*.exe } |
Format-Table</p></td>
<td><p>Look for All exe in C:\Windows\System32 across multiple PCs</p>
<p>Can <strong>consider | Out-GridView</strong> for nicer filtering as
well</p></td>
</tr>
</tbody>
</table>

## 

## Windows Log Investigation

<table>
<colgroup>
<col style="width: 51%" />
<col style="width: 48%" />
</colgroup>
<thead>
<tr>
<th><strong>Command</strong></th>
<th><strong>Tips</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Get-WinEvent -ListLog *</td>
<td>List all log sources</td>
</tr>
<tr>
<td>Get-WinEvent -ListLog Security | Format-List Property *</td>
<td>List events from Security log</td>
</tr>
<tr>
<td>Get-WinEvent -FilterHashtable @{LogName=’System’; ID=7045 }
-MaxEvents 3 | Format-List</td>
<td>List event logs in list</td>
</tr>
<tr>
<td>Get-WinEvent -ListLog * -ComputerName xxx</td>
<td>Get logs from computer name xxx</td>
</tr>
<tr>
<td>Get-WinEvent -ListProvider *Policy*</td>
<td>Get event log provider names that contain a specific string</td>
</tr>
<tr>
<td>(Get-WinEvent -ListProvider Microsoft-Windows-GroupPolicy).Events |
Format-Table Id, Baseline</td>
<td>Get logs from Microsoft-Windows-GroupPolicy</td>
</tr>
<tr>
<td>hayabusa.exe csv-timeline --directory C:\logs\ -o hayabusa.csv
–no-color</td>
<td><p>--directory are where logs are stored</p>
<p>-o output to CSV</p>
<p>Use Timeline Explorer to read hayabusa.csv</p>
<p>Drag Level to the top to filter</p>
<p>Then drag Rule Title to the top to filter further</p></td>
</tr>
<tr>
<td>Get-WinEvent -LogName ‘Microsoft-Windows-AppLocker/EXE and DLL’ |
Select-Object -First 10</td>
<td>Identify what was executed using AppLocker, only if AppLocker is
enabled!</td>
</tr>
<tr>
<td>Get-WinEvent -LogName ‘Microsoft-Windows-AppLocker/EXE and DLL’ |
Where-Object -Property Id -EQ 8004</td>
<td><p>AppLocker logs blocked executables in event ID 8004</p>
<p>AppLocker logs successful EXE or DLL execution in event ID
8002</p></td>
</tr>
</tbody>
</table>

## Windows Malware Investigation

Use strings, regshot, procmon

## Windows Dump Password

<table>
<colgroup>
<col style="width: 51%" />
<col style="width: 48%" />
</colgroup>
<thead>
<tr>
<th><strong>Command</strong></th>
<th><strong>Tips</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>secretsdump.py -system registry/SYSTEM -ntds “Active
Directory/ntds.dit” LOCAL -outputfile wow -history</p>
<p>sed -i ‘/$:/d’ wow.ntds</p></td>
<td><p>Extract credentials from ntds.dit using secretsdump.py</p>
<p>Extracted files will have “wow” appended</p>
<p>Sed command is to remove machine accounts, which are not
useful</p></td>
</tr>
<tr>
<td>cat wow.ntds | awk -F: ‘{print $3}’ | sort | uniq -c</td>
<td>To identify LANMAN password hashes after using secretsdump.py</td>
</tr>
<tr>
<td><p>copy C:\Windows\System32\config\SAM &amp;
C:\Windows\system32\config\SYSTEM to Desktop</p>
<p>If cannot SAM and SYSTEM due to Windows using it:</p>
<ol type="1">
<li><p>Regedit</p></li>
<li><p>Navigate to HKLM\SAM\SAM</p></li>
<li><p>Right click second SAM &gt; Export &gt; Save as Registry Hive
Files &gt; save with name SAM</p></li>
<li><p>Navigate to HKLM\SYSTEM</p></li>
<li><p>Right click SYSTEM &gt; Export &gt; Save as Registry Hive Files
&gt; save with name SYSTEM</p></li>
</ol>
<p>Launch cmd with admin rights</p>
<p>start mimikatz.exe</p>
<p>lsadump::sam /system:C:\Users\xx\Desktop\SYSTEM
/SAM:C:\Users\xx\Desktop\SAM</p>
<p>hashcat -m 1000 -a 0 hash.txt
/usr/share/wordlists/passwords.txt</p></td>
<td>Manual way to extract local user hashes</td>
</tr>
</tbody>
</table>

## Convert Unix Timestamp

| **Command**                      | **Tips**               |
|----------------------------------|------------------------|
| Get-Date -UnixTimeSeconds xxxxxx | Convert unix timestamp |

## Wordlist Commands

| **Command** | **Tips** |
|-------------|----------|

<table>
<colgroup>
<col style="width: 51%" />
<col style="width: 48%" />
</colgroup>
<thead>
<tr>
<th><p>$firstnames = Get-Content firstname.txt</p>
<p>$lastnames = Get-Content lastname.txt</p>
<p>$(ForEach ($first in $firstnames) { ForEach ($last in $lastnmes) }
$first.$last@companyname.com } } ) | Out-File
“emailaddress.txt”</p></th>
<th>Combine wordlists in powershell</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

## PowerShell Compare Baseline

Assuming a baseline from a clean machine has already been generated

**First, get your current PC baseline**

`Get-Service \| Select-Object -ExpandProperty Name \| Out-File
services.txt`  

`Get-ScheduledTask \| Select-Object -ExpandProperty TaskName \| Out-File
scheduledtasks.txt`  

`Get-LocalUser \| Select-Object -ExpandProperty Name \| Out-File
localusers.txt`  

**Second, put the output into a variable**

`\$servicebaseline = Get-Content services.txt`  

`\$cleanmachineservices = Get-Content cleanmachineservices.txt`  

**Third, Compare.**

`Compare-Object \$servicebaseline \$cleanmachineservices`  

Look for “SideIndicator” that indicates that something is different.

**If comparing file content**

`Compare-Object -ReferenceObject (Get-Content -Path .\before.txt)
-DifferenceObject (Get-Content -Path .\after.txt)`  
