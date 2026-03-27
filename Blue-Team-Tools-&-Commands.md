## Volatility 3

## Obtain Volatility 3 on Linux system
`git clone https://github.com/volatilityfoundation/volatility3.git`  
`cd volatility3/`  
`python3 vol.py <commands>`  

## Volatility3 Memory Analysis commands

| Command | Description |
| -- | -- |
| vol -q -f xxx.mem windows.netscan > netscan.txt | Scan windows memory for network connections |
| vol -q -f xxx.mem -r pretty windows.pstree > pstree.txt | List process in tree, ugly output though |
| vol.py -f xxx.img -r pretty windows.pstree \| cut -d '\|' -f 1-11 > pstree-sliced.txt | List process in tree, better output but some info cut off |
| grep <pid> pstree-sliced.txt | Get entries specific to the PID |
| vol.py -f xxx.img -r pretty windows.pstree --pid \<pid> \| cut -d '\|' -f 1-11 | List entries related to the PID |
| vol -q -f xxx.mem windows.pslist > pslist.txt | List process in list |
| vol -q -f xxx.mem windows.psscan > psscan.txt | List all processes, even ended ones |
| grep -v "N/A" psscan.txt | List ended processes from psscan outputs |
| vol -q -f xxx.mem windows.cmdline > cmdline.txt | List command lines in process memory |
| vol -q -f xxx.mem windows.dlllist > dlllist.txt | List DLLs |
| vol -q -f xxx.mem windows.malfind > malfind.txt | List potential malicious content in memory. Look for PAGE_EXECUTE_READWRITE, MZ at start of file header, weird process name & weird parent process. |
| vol -q -f xxx.mem windows.filescan > filescan.txt | List files |
| for plugin in windows.netscanwindows.pstree windows.psscan windows.cmdline windows.filescan windows.dlllist windows.malfind; do vol -q -f xxx.mem $plugin; IH.$plugin.txt; done | Combine all of them to output to separate files |
| https://blog.onfvp.com/post/volatility-cheatsheet/ | Refer to this blog for vol3 cheatsheet |
  
## Volatility2 Memory Analysis commands

| Command | Description |
| -- | -- |
| volatility -f image.mem imageinfo | Get Profile of image.mem |
| volatility --info \| grep Win10 | Get all profiles related to Win10 |
| volatility --info \| grep Win2012R2 | Get all profiles related to Win Server 2012R2 |
| --profile=Win10x64_15063 | Win10 x64 10.0.15063.0 |
| --profile=Win10x86_15063 | Win10 x86 10.0.15063.0 |
| --profile=Win7SP1x64_24000 | Win7 SP1 x64 6.1.7601.24000 |
| --profile=Win7SP1x64_24000 | Win7 SP1 x64 6.1.7601.24000 |
| volatility -f image.mem --profile=x pslist | List Processes in Image |
| volatility -f image.mem –profile=x pslist | List Processes in process tree format |
| volatility -f image.mem –profile=x psscan | List Processes by scanning image for EPROCESS blocks |
| volatility -f image.mem –profile=x cmdline | List Processes Command Line Arguments |
| volatility -f image.mem –profile=x hivelist | List Registry files in memory |
| volatility -f image.mem –profile=x dumpregistry -o <virtual memory offset> –dump-dir=./ | Dump Registry files in memory (Get Virtual Address from the hivelist command first) |
| volatility -f image.mem –profile=x dlllist -p x | List specific Process DLLs and Command Line Arguments (_-p x = specific process ID_) |
| volatility -f image.mem –profile=x getsids -p x | List SIDs (primary token and user account name) used to start specific process (_-p x = specific process ID_) |
| volatility -f image.mem –profile=x procdump -p xx –dump-dir==. | Dump Process |
| volatility -f image.mem –profile=x memdump-p xx –dump-dir==. | Dump Memory Section |
| vol.py -f image.mem –profile=x malprocfind | **SIFT VM SPECIFIC:** Identify processes with potentially wrong path, parent, cmdline. Look for processes with most amounts of “false” |
| vol.py -f image.mem –profile=x pstotal –cmd –output=dot –output-file=graph.dot | **SIFT VM SPECIFIC:** Visualize processes |
| xdot graph.dot | **SIFT VM SPECIFIC:** View visualized process after above command |
| vol.py -f image.mem –profile=x -B baseline.img processbl -U 2>>error.log | **SIFT VM SPECIFIC:** Compare baseline memdump to suspect memdump, to identify processes that were present in suspect memdump, but not in baseline memdump |
| vol.py -f image.mem –profile=x -B baseline.img processbl 2>>error.log | **SIFT VM SPECIFIC:** Compare baseline memdump to suspect memdump to identify processes that were present in both baselin and suspect memdump. Look at PFound column. “True” if process can be found in baseline. False if it’s not. |
| https://github.com/volatilityfoundation/volatility/wiki/command-reference | For full list of commands, refer to the URL on the left |

## General strings memory analysis
| Command | Description |
| -- | -- |
| strings xxx.mem > strings-ASCII.txt | Extract all ASCII strings in memdump |
| strings -e l xxx.mem > strings-UL16 | Extract all Unicode 16 bit little endian strings. Its lower case L. |
| strings -e b xxx.mem > strings-UB16 | Extract all Unicode 16 bit big endian strings |
| grep -i -h 'windows\\system32\\analytics' strings*.txt \| sort -u | -i for case insensitive, -h to omit file name info |
| grep -C 5 xxx.exe dlllist.txt | -C 5 to show 5 lines of context before and after each string match |

## Autoruns
Obtain autoruns from https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns
  
Then execute it with `autorunsc.exe /accepteula -a * -c -h -s '*' -nobanner`  
-a * means all autostart entries  
-c means output as CSV  
-h means also look for image hijacks.  
-s * means also look for autostart services and non-disabled drivers.  
May need to double confirm that the switches really work as expected though, maybe -a * -c works to capture everything :)  
  
## Analyze Autoruns output in CSV
1)	Load into Timeline Explorer  
  
2)	Click on tiny Filter icon inside “Signer” column  
a.	Tick (Blanks)  
b.	Tick all that start with (Not verified)  
c.	Tick (Verified) strange publishers that aren’t major software publishers  
d.	Probably tick non-Microsoft ones to see see look look first  
e.	Do NOT skip Sysinternals! PSExec is in it!  

3)	Click on tiny Filter icon inside “Enabled” column  
a.	Tick enabled  
  
4)	Look at Services Category  
a.	Look at Entry Location, Description, Image Path and Launch String columns for strange stuff  

5)	Look at Drivers  
a.	Unsigned drivers are strange.  
b.	Take their hash and look up on VirusTotal!  

6)	Look at Tasks  
a.	Look at Image Path & Launch String for strange stuff, like .bat in C:\Windows  

7)	Look at KnownDLLs  
a.	Is a registry key, hardcodes path info for critical DLLs  
b.	Attacker could add their own DLL files for DLL Order Hijacking in here  
c.	Check Image Path to see if they’re unusual 

8)	Look at Logon  
a.	Shell Folders keys could contain links to malware to run upon user logon  
b.	Check Entry Location, Entry, Image Path and Launch String to see if there’s weird registry entries  
  
9)	Look at Explorer  
a.	EPP entries point to Microsoft Defender  
  
## Eric Zimmerman Tools Prep
1) Download .NET 9.0 from https://dotnet.microsoft.com/en-us/download/dotnet/9.0  
2) Download Eric Zimmerman tools from https://ericzimmerman.github.io/#!index.md

## PeCmd (Prefetch Analysis)
  
Commands below are in assumption you:
1. Have extracted relevant artifacts either by copying out manually or using KAPE and mounted it to G:
2. You have navigated to the folder holding Eric Zimmerman Tools with cd C:\Tools\EricZimmermanTools\ 
  
| Command | Description |
| -- | -- |
| pecmd -d G:\Windows\Prefetch --csv C:\Users\admin\Desktop --csvf prefetch.csv | Analyze *all* Prefetch files and output to CSV |
| pecmd pecmd -f POWERSHELL.exe-51331GH.pf | Analyze *single* Prefetch file and output to console |

## Prefetch Analysis Notes
  
1. Time of execution is "Created On" time
2. Last time of execution is "Last Run" time
3. Look at any file path in the prefetch analysis output for hints of which user might have executed it
3. Prefetch may collect data up to 10 seconds. If you're looking at execution time, you might need to take Created On time and minus ~10 seconds

## AppCompatCacheParser (Appcompatcache Analysis)

Commands below are in assumption you:
1. Have extracted relevant artifacts either by copying out manually or using KAPE and mounted it to G:
2. You have navigated to the folder holding Eric Zimmerman Tools with cd C:\Tools\EricZimmermanTools\ 
  
| Command | Description |
| -- | -- |
| appcompatcacheparser.exe -f G:\C\Windows\system32\config\SYSTEM --csv C:\output\execution --csvf appcompatcache.csv | Parse appcompatcache into csv |

## Amcache
Commands below are in assumption you:  
1. Have extracted relevant artifacts either by copying out manually or using KAPE and mounted it to G:
2. You have navigated to the folder holding Eric Zimmerman Tools with cd C:\Tools\EricZimmermanTools\ 

| Command | Description |
| -- | -- |
| amcacheparser -i -f G:\C\Windows\AppCompat\Programs\Amcache.hve --csv C:\output\execution --csvf amcache.csv | Parse amcache to csv. MUST HAVE -i |


## MFTECmd MFT Analysis
Note that timestamps may appear to be in UTC+0. Do your due diligence.
| Command | Description |
| -- | -- |
| MFTECmd.exe -f E:\C\$MFT --csv C:\temp --csvf mft.csv | Output MFT to CSV, load into Timeline Explorer |
| MFTECmd.exe -f $J -m ..\$MFT --csv C:\temp --csvf usnjrnl.csv | Output USNJrnl to CSV |

## USNJrnl Analysis Notes
1. Before launching usnjrnl.csv, launch Timeline Explorer first
2. Then click Tools > Date Time Format > add .ffffff (1 full stop + 6x f) at the end of it.
3. Need to add fractional seconds because UsnJrnl checks at fast rate