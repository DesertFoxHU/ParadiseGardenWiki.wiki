### Every custom tree has its own sapling item.
### The saplings will always be placed on top of the clicked block.
***

Sample code for sapling <br>
(located in _\plugins\ParadiseGarden\types\<YourCustomTreeID>.yml_ , however you need to create a custom tree first!)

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
  placeable_everywhere: true
  placeable:
    - MaterialID or GroupID
```
***

## Meaning:
### Material:
Pretty self-explanatory<br>

### Grow Time
You can change the required grow time for the trees (_in seconds_), the time will change for every individual sapling.<br>
If you want to make it fixed, just set _min_'s and _max_'s to the same value.<br>

### Placeable
You can set where the sapling can be placed. You can add Materials or GroupIDs.<br>
If you add **ALL** (which is a GroupID defined by the plugin) the sapling can be placed anywhere.<br>
If placeable_everywhere is true then this has no effect.
