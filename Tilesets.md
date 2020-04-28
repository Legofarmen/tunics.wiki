_The information here appends the solarus documentation on quest data files specification (http://www.solarus-games.org/doc/latest/quest.html)_

A tileset is comprised of the following files:

  * [tilesetname].tiles.png - The graphics for tiles such as walls and floors 
  * [tilesetname].entities.png - The graphics for entities such as doors and pots 
  * [tilesetname].dat - A data file listing the tiles that can be used as assets in the game engine.

All dungeon tilesets (filename starting with _dungeon__) must be interchangable, meaning they must have identical data files. This is easily achieved by using the tileset template located in gfx_dev to generate the .png and copying an existing .dat and renaming it.

Within dungeon tilesets there are six "families" which separate them regardless of color palette. More precisely they differ in how walls, doors, stairs, corners and borders look. Together they represent all of the differently styled dungeons existing in A link to the past:

  * Brick
  * Smooth brick
  * Cave
  * House
  * Ganon's tower
  * Ice

# tileset_name.tiles.png layout 

This is a full tileset .png

[[img/tile_set_example.png]]

***

Of this image, these are the common elements parts of the .png, which ARE NOT affected by the the tileset palette.

[[img/tile_set_example_common.png]]

***
These are the common elements which ARE affected by the tileset palette. It also adds the "black" details of the previous commons so that a baseline "black" is established.

[[img/tile_set_example_main.png]]

***
This is the "Family" part. In this case it is a "brick" type, also affected by the palette.

[[img/tile_set_example_detail.png]]

## Primary and secondary tiles 
There are some primary and secondary elements in the tileset. One of the available elements (yellow) is chosen and copied to the primary (blue) slot. 

[[img/tile_set_example_primaries.png]]

These are the tiles that have alternatives:
  * Wall statue
  * Wall pillar
  * Entrance pillars
  * Statue
  * Floor
  * Big barrier
  * Small barrier
  * Drapes

Always use the primary element when making a [[component|components]] unless there is a real good reason to specifically choose one from the secondaries. A fairy room, for example, could do well with specifically selecting a fairy statue. Some water elements traditionally use the snake head wall statue etc.

This way, when primary elements can be set for the tileset, and selected in the components, dungeon will be more unique. 

It's easiest to arrange the primary elements once the .png has been generated.

## Floor 
The dungeon will select two floor tiles from the the six primary floor tiles, at random, and use them for all rooms. 

# tileset_name.entities.png layout

As far as we can tell not all elements in this file is used. However, the doors are used and we apply the palette to the whole .png.

[[img/tile_set_example_entities.png]]

# Using the tileset_template.psd and entities_template.png

Tileset_template.psd templates contains a number of mask with solid color layers attached to them. All you have to do is determine the palette you want to use and apply the colors to these solid layers. Select only one of the tileset families and hide the others.

Use entities_template.psd in the same manner.

# Palette 

All palettes used are saved in palettes.psd. Add new ones.

When creating a new palette, avoid colors darker than the equivalent of #333 for the tileset to work properly with common sprites as shadows and such.

[[img/tile_set_example_apply.png]]





