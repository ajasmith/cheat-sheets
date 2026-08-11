# Powershell cheat sheet

### Hash tables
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



