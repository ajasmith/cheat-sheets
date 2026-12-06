# Powershell cheat sheet

## Shorthands
Don't use shorthands in scripts - only for quick bodging.
```ps
?        # -->  Where-Object
%        # -->  ForEach-Object
ps       # -->  Get-Process
kill     # -->  Stop-Process
gi       # -->  Get-Item
gci      # -->  Get-ChildItem
gc       # -->  Get-Content
gp       # -->  Get-ItemProperty
sort     # -->  Sort-Object
select   # -->  Select-Object
sls      # -->  Select-String (like grep)
```

### Examples
Kill all copilot processes
```ps
ps | ? ProcessName -like "copilot*" | kill -Force
```

Top five edge processes by cpu use
```ps
ps | ? ProcessName -eq "msedge" | sort CPU -Descending | select -First 5
```

List all H1 headings in all markdown docs in the directory
```ps
gci -Recurse *.md | sls "^#\s"
```


Rename bandcamp compilation filenames to `[number] [artist] - [title].aiff` from `[artist] [album] - [number] [title].aiff` (remove `-WhatIf` to actually do it)
```ps
gci -File -Filter '*.aiff' | % {
  if ($_.Name -match '^(?<prefix>.+) [album]- (?<number>\d{2}) (?<suffix>.+\.aiff)$') {
          $newName = "$($Matches.number) $($Matches.prefix) - $($Matches.suffix)"
          Rename-Item -LiteralPath $_.FullName -NewName $newName -WhatIf}}
```


## Hash tables
See [here](https://learn.microsoft.com/en-us/powershell/scripting/learn/deep-dives/everything-about-hashtable?view=powershell-7.6) for lots of detail.
```ps
# Create
$hashTable = @{}

# Add (types do not have to be strings)
$hashTable.Add("key1", "value1")

# Lookup
$value2 = $hashTable["key2"]

# Remove
$hashTable.Remove("key3")

# Clear
$hashTable.Clear()

# Inline initialisation
$person = @{ firstname = "bob"; lastname = "smith"}
```



