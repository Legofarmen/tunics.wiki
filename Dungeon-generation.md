The dungeon generator is split into three separate tiers.

# Quest 

The quest tree tier is only concerned with high level features like the existence of and dependencies between treasures and obstacles. It determines in which order the different equipment items should appear in a game.

# Dungeon 

The dungeon layout tier accepts a quest tree and produces a corresponding set of specifications for individual rooms.

Based on tier the dungeon sets:
  * Enemy toughness
  * Tileset (at semi-random)

Based on the tileset family selected the dungeon sets:
  * Music
  * Sprites for destructables

Based on tier and tileset family the dungeon sets:
  * Enemy types

Each dungeon will contain rooms with at least these properties:
  * An entrance
  * One or more small keys in small chests
  * A map in a small chest
  * A compass in a small chest
  * A big key in a small chest
  * An item in a big chest
  * An obstacle for the item
  * A boss entrance
  * A boss room

# Room
The room layout tier accepts a single room specification and allocates [[component|components]] fulfilling the specified requirements.

Before any components are included, a floor is randomly selected and all four walls and corners are included.

The room is then populated in the following order:
  - Doors
  - Obstacles
  - Treasures
  - Puzzles and obstacles for items acquired in earlier tiers
  - Fillers

Among the components of a certain type, one of those whose direction, door mask and spatial mask fits is randomly selected.

Not all rooms serve a function to the current dungeon. Some rooms are just filled with obstacles for equipment already acquired, puzzles and fillers.

Dungeons may also have cul-de-sac rooms, which can be empty, a trap or a fairy room. These may or may not be hidden.

Read up on [[assets]] to better understand the components and how the room is built.