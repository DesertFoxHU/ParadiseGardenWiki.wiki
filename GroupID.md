### GroupIDs are collections of materials
### They are located in _\ParadiseGarden\groupids_

**The plugin automatically generates some GroupID if the groupids directory doesn't exist**<br>

### Sample: groupids\DIRTS.yml
```
defined_materials:
  - GRASS_BLOCK
  - DIRT
  - COARSE_DIRT
  - ROOTED_DIRT
  - PODZOL
```

### Currently only can be used for set the allowed materials for sapling placing. Example:
```
sapling:
  placeable_everywhere: false
  placeable:
    - DIRTS
```
The example above allows the saplings to be placed on **GRASS_BLOCK, DIRT, COARSE_DIRT, ROOTED_DIRT** and **PODZOL**<br>

### You can even mix them with Materials:
```
sapling:
  placeable_everywhere: false
  placeable:
    - COBBLESTONE
    - DIRTS
    - STONE
```

### The GroupID's name is always same as the yml file name, but if you rename the file dont forget to reload the server
### You can create as many GroupIDs as you wish.






