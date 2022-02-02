# Information:
Values between `< >` means its neccessary to fill it, while `[ ]` means its optional

# Commands:
* `/pgarden` - Shows the list of commands
* `/pgarden setTexture <value>` - Changes the texture of a `PLAYER_HEAD`, the value is usually a very long string you can get from custom head websites.
* `/pgarden getTexture` - Shows the texture value of a `PLAYER_HEAD`
* `/pgarden setLocation1` - Set the first location. Used to save a schematic
* `/pgarden setLocation2` - Set the second location. Used to save a schematic
* `/pgarden save <TreeID> [-exclude:MATERIAL]` - Saves the choosen region as a schematic.<br>
Example command: /pgarden save Test -exclude:STONE<br>
With the exclude tag you can set one material to be not saved into the schematic.
* `/pgarden create <TreeID>` - Creates a blank tree type
* `/pgarden loadSchematic <TreeID>` - Loads a custom tree's schematic.
* `/pgarden getSapling <TreeID>` - Gives the sapling of a custom tree.
* `/pgarden removeAll <TreeID>` - Removes all placed custom trees from everywhere. This only affects trees which grown from saplings.
* `/pgarden createMaterialGroup <GroupID>` - Creates a new MaterialGroup, see: [MaterialGroup](https://github.com/DesertFoxHU/ParadiseGardenWiki/wiki/MaterialGroup)

# Edit Commands:
* `/pgarden edit <TreeID>` - Starts a new edit session, see: [Edit Sessions](https://github.com/DesertFoxHU/ParadiseGardenWiki/wiki/Edit-Sessions]
* `/pgarden setSaplingLocation` - Sets the `sapling` point of a custom tree. This is the point where the schematic will start to build itself.
* `/pgarden edit quit` - Exits edit mode