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

`enabled` - If its true all block's properties will be overwritten
`make_blocks_breakable` - Sets all of the blocks breakable
