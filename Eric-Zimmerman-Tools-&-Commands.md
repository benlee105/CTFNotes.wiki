## Tools Prep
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