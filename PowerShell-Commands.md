### Alternate Data Streams

- Find files with alternate data streams in it  
`dir C:\ /s /r | findstr /e ":$DATA"`  
  
- If really cannot find file with ADS in it, use this method to list ALL  
`Get-ChildItem C:\ -Recurse -Force -File -ErrorAction SilentlyContinue | 
ForEach-Object { Get-Item -Path $_.FullName -Stream * -ErrorAction SilentlyContinue } | 
Where-Object { $_.Stream -ne '::$DATA' } | ForEach-Object { "$($_.FileName):$($_.Stream)" } | Out-GridView`

- Search for file name  
`dir /s *portion of filename*`  

- Method 1 to read ADS content (_Zone.Identifier is an example, it could be a hidden file instead_)  
`notepad filename.txt:Zone.Identifier`  

- Method 2 to read ADS content (_Zone.Identifier is an example, it could be a hidden file instead_)  
`Get-Content “filename.txt” -Stream Zone.Identifier`

### File related commands

- Get file type

