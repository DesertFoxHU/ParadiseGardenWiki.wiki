Config of custom trees located in `\plugins\ParadiseGarden\types`

They look like this:
```yaml
sapling:
  material: <MATERIAL>
  grow_time:
    min: <floating number>
    max: <floating number>
  enchantments:
  - ''
  name: '§2Test sapling'
  unbreakable: <true/false>
  #custom_model: 0
  lore:
  - ''
  placeable_everywhere: <true/false>
  placeable:
    - MaterialID or GroupID
blocks_override:
  enabled: <true/false>
  make_blocks_breakable: <true/false>
block_groups:
  <ID>:
    breakable: <true/false>
    drop_as_vanilla: <true/false>
    drops:
      - '<ItemID> <amount> <chance>'
    regenerate:
      enabled: <true/false>
      min: <floating number>
      max: <floating number>
      chance: <chance between 0-100>
      conditions:
      - 'condition1'
      - 'condition2 OR condition3'
    data:
      texture: <string>
```
You can read more from `sapling section` here: [Sapling](https://github.com/DesertFoxHU/ParadiseGardenWiki/wiki/Sapling)

# Block Override section
```yaml
blocks_override:
  enabled: <true/false>
  make_blocks_breakable: <true/false>
```

`enabled: <true/false>` - If its true all block's properties will be overwritten<br>
`make_blocks_breakable: <true/false>` - Sets all of the blocks breakable

# Block Groups
```yaml
block_groups:
  <ID>:
    breakable: <true/false>
    drop_as_vanilla: <true/false>
    drops:
      - '<ItemID> <amount> <chance>'
    regenerate:
      enabled: <true/false>
      min: <floating number>
      max: <floating number>
      chance: <chance between 0-100>
    data:
      texture: <string>
```
The plugin always fill this section when this tree's schematic is saved (`/pgarden save <TreeID> command`).<br>
The same type blocks will share the same `BlockGroup` and the ID usually the material's name.<br>

**For example here is AppleTree.yml:**
```yaml
block_groups:
  OAK_LEAVES:
    breakable: false
  CUSTOM_HEAD_TEXTURE-1:
    breakable: true
    drop_as_vanilla: true
    regenerate:
      enabled: true
      min: 5
      max: 20
      chance: 100
    data:
      texture: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvOGNhZmVmMjhjNzQ1NjIzMGU2ZDI2MTgwMmJjNjI2ZTBkOTRhNjU5YmIyYmJmNTljMjdmZjZhNTU0ZWIxOWQ4NSJ9fX0=
  DIRT:
    breakable: false
  OAK_LOG:
    breakable: false
```
You can see only `PLAYER_HEAD` has some expectional naming rule.<br>
Thats because every `PLAYER_HEAD` with different texture values count as **different block type**.<br>
This way you can have for example a tree with grape and apple looking custom heads and have them different drops or behaviour.<br>

`Dont` add new entries here.
## So lets talk about what every setting do:

`breakable: <true/false>` - Makes this block type breakable or non-breakable, this will be ignored if `make_blocks_breakable: <true/false>` set to true
`drop_as_vanilla: <true/false>` - When the block breaks it will try to drop the vanilla drop. This works in every aspect: you dont get anything in `CREATIVE` mode

### Regenaration
```yaml
    regenerate:
      enabled: <true/false>
      min: <floating number>
      max: <floating number>
      chance: <chance between 0-100>
      conditions:
      - 'condition1'
      - 'condition2 OR condition3'
```
`enabled: <true/false>` - If the value is true the block can regenerate<br>
`min: <floating number>` - Minimum time to regenerate this block in secs, can be floating number, but cant be negative<br>
`max: <floating number>` - Maximum time to regenerate this block in secs, can be floating number, but cant be negative<br>
If you dont want to random generate the regenerate time just set `min` and `max` to the same value.<br>
`chance: <chance between 0-100>` - Chance to regenerate, if its failed the block will wait for another attempt with a number generated within `min` and `max`<br>
`conditions` - Conditions are a bit complex part of the system, so they have its own page: [Conditions](https://github.com/DesertFoxHU/ParadiseGardenWiki/wiki/Conditions)

# Data
```yaml
    data:
      texture: <string>
```
You can change player heads texture 