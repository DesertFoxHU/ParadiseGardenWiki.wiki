### Every custom tree has its own sapling item.
### The saplings will always be placed on top of the clicked block.
***

Sample code for sapling <br>
(located in `_\plugins\ParadiseGarden\types\<YourCustomTreeID>.yml_` , however you need to create a custom tree first!)

```
sapling:
  material: OAK_SAPLING
  grow_time:
    min: 10
    max: 15
  enchantments:
  - ""
  name: "Best Sapling"
  unbreakable: true
  #custom_model: 0
  lore:
  - ""
  sapling_destroy:
    enabled: true
    drop_sapling: true
  placeable_everywhere: true
  placeable:
    - MaterialID or GroupID
```
***
# Explanation:

### Grow Time
You can change the required `grow time` for the trees (in seconds), the time will be `randomized` for each individual sapling.<br>
If you want to make the time `fixed`, just set `min`'s and `max`'s to the same value.<br>

### Sapling Destroy
`enabled: <true/false>` - If the value is `true` the sapling can be destroyed like a normal block. **The vanilla non-breakable blocks will remain non-breakable!**<br>
`drop_sapling: <true/false>` - If the value is `true` the destroyed sapling will be dropped normally.<br>

### Placeable
You can set where the sapling can be placed. You can add `Material`s or [MaterialGroup](https://github.com/DesertFoxHU/ParadiseGardenWiki/wiki/MaterialGroup)s.<br>
If `placeable_everywhere` is `true` then this will be `ignored`.
