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