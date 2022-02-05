`ParadiseGarden` uses its own schematic format and no other format will be ever supported.<br>
Its currently stored in `yaml` files, stored in `\plugins\ParadiseGarden\types\schematics`<br>

# Format
```yaml
schematic:
  list:
  - <RelativeX> <RelativeY> <RelativeZ> <BlockData> <BlockGroup> 
  relative_corner:
    pos1: <X> <Y> <Z>
    pos2: <X> <Y> <Z>
```

`Relative coordinates` - The distance from the center<br>
`BlockGroup` - The generated BlockGroup which is connected with `BlockGroups` in `\plugins\ParadiseGarden\types`<br>
`Relative Corners` - As the name mentions only the distance from center is stored, used for determine area of a custom tree.<br>

The `center block` is stored amongst the other blocks and counts as a `Sapling Point`<br>
So when you place down a sapling the schematic's center will be placed on that<br>
