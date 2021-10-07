### Select all animals in your zoo

Here are different ways to select all animals in your zoo:

```lua
local animals = findType("animal")
```

```lua
-- using Arluq
include "modules/ZtModArchive/ArluqTools/scripts/arluq.lua"

local animals = aq.collection.findAllAnimals()
```

```lua
-- using Arluq
include "modules/ZtModArchive/ArluqTools/scripts/services/CollectionService.lua"

local animals = CollectionService.findAllAnimals()
```

```lua
-- using Arluq
include "modules/ZtModArchive/ArluqTools/scripts/arluq.lua"

local animals = aq.collection.getMatch(animal)
```

### Select the first animal from a list (table)

```lua
local firstanimal = resolveTable(animals[1].value) -- Lua indexing starts at 1
```

### Loop over each animal of a list (table)

```lua
local listCount = table.getn(animals)
for i = 1, listCount, 1 do
    local animal = resolveTable(animals[i].value)
end
```