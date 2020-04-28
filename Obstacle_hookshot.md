An [[obstacle|obstacles]] which uses holes or level differences to hinder progress unless the player has the hookshot.

The following snippet is required in the script for each component:

    local map, data = ...

    local hookshoot = require 'maps/components/obstacle_hookshot/obstacle_hookshot'

    hookshoot.init(map, data)

The obstacle commonly consists of a moat or chasm which must be traversed using the hookshot on a block or chest on the other side.

Hookshoot obstacles are usually big, a necessity of the graphic tiles involved, although one can use holes instead of chasms. To save space, The treasure_obstacle_chest and treasure_open_chest tiles must be placed as a hookshot targets and the helper will put either chests or blocks in their place, depending on the instructions from room.

This means the map requires does not require any special entities apart from the common obstacle tiles, but they must be placed as hookshot targets.

If the design requires more blocks to ensure progress in all directions, place the appropriate block entities. 

Rules about holes in [[Component design guidelines]] apply.
