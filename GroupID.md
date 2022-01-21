### MaterialGroups are collections of materials
### They are located in _\ParadiseGarden\materialGroup_

**The plugin automatically generates some MaterialGroup if the groupids directory doesn't exist**<br>

### Sample: materialGroup\DIRTS.yml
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

### The MaterialGroup's name is always same as the yml file name, but if you rename the file dont forget to reload the server
### You can create as many MaterialGroups as you wish, use /pgarden createMaterialGroup <GroupID>.






