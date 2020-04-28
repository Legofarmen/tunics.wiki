Obstacles require an equipment item in order to progress. The item required can be the treasure for the current tier or an item received in an earlier tier.

# Direction

Obstacles have directions, indicating for which directions they can be used. 

The directions (one or more of nsew) is part of the map id, inserted before the mask.

Many obstacles, like those for lamp and bow can be use fore every direction, unless some doors are obscured as indicated by the spatial mask.

Other obstacles, like those for flippers and hookshot, can only have three directions at most.

Obstacles do not necessarily need a door [[mask]] which allows entry from all directions, but all entry directions and all exit directions must be accommodated by the sum of the obstacle components.

The map does not include any doors, these are included by the helper.

# Masks for obstacles 

Some obstacles needs to add to the door mask. Be sure to read and understand [[mask]].

# Helper 

All obstacle maps script file includes a short code snippet which include the helper for the obstacle.

For example, a hookshot obstacle map script has the following content:

    local map, data = ...

    local hookshoot = require 'maps/components/obstacle_hookshot/obstacle_hookshot'

    hookshoot.init(map, data)

Likewise a lamp obstacle map has a similar script, but also sends a timeout for the torches to be used in the room:

    local map, data = ...

    local lamp = require 'maps/components/obstacle_lamp/obstacle_lamp'

    lamp.init(map, data, 3000)

This includes the helper lua-script and runs the init with the information sent to the room from dungeon in _map_ and _data_. The init then acts on a number of entities which needs to be present in the map. Some entities are required for all obstacle maps while some are specific to the item and are listed in each obstacle type (see list at bottom).

# Strict obstacles 
The player should be able to overcome an obstacle _only_ with the specific item for which it was designed. Take extra care not to allow other items to solve the obstacle.

Example: The obstacle_glove below is no good since it can be overcome with the hookshot.

[[img/bad_obstacle1.png]]

# Common entities 

## treasure_obstacle_chest 

An obstacle can have one or more exits or a treasure, or both, and they must all require the item in question to reach. Sometimes the treasure is hidden and needs interaction to be displayed (as with a bow or lamp), sometimes it is visible but beyond an obstacle (as with hookshot).

A placeholder must exist for where the chest will exist with the name _treasure_obstacle_chest_. If the helper gets information that one should exist it will create one where this placeholder is. If other entities or tiles acompany the chest, a block, lamp or carpet, these entities must also be dynamic tiles and named with the prefix _treasure_obstacle__

## treasure_open_chest 

In a room with an obstacle there can also be a chest which does not need an item to reach, a _treasure_open_. If [[room]] reqiures that an obstacle and a _treasure_open_ should exist in the same room, [[room]] will always try to put this in as a [[treasure_open]] component, outside of the obstacle component. This is not always possible and for that reason all obstacle components must have a placeholder for a chest which can be reached without an item.

As before, there must be a placeholder named _treasure_open_chest_, and any accompanying tiles must be prefixed _treasure_open__.

# List of obstacle types 

The following obstacles are implemented:

  * [[obstacle_bow]]
  * [[obstacle_weakwall]]
  * [[obstacle_veryweakwall]]
  * [[obstacle_flippers]]
  * [[obstacle_glove]]
  * [[obstacle_hookshot]]
  * [[obstacle_lamp]]
  * [[obstacle_puzzle]]