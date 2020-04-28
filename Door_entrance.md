The entrance door is a full size room, always with a 777 spatial mask and with a 000 door mask.

The map script requires the following snippet:

    local map, data = ...

    local door_entrance = require 'maps/components/door/door_entrance'

    return door_entrance.init(map, data, 3)

A few tiles are required for the door animation.

Apart from the wall and the primary entrance pillar tiles, the door_main_floor tiles must extend all the way "down".  

[[img/door_entrance_1.png]] 

***

Add the streams with direction up, speed 128 and no allowances on anything. Add the door_main.2.floor.1 as a custom entity and name it _entrance_carpet_. 
 
[[img/door_entrance_2.png]] 

***

Add the tiles surrounding the door.  

[[img/door_entrance_3.png]]

***

Add the door_normal. Name it _door_entrance_. Add the sensor. Name it _sensor_.  

[[img/door_entrance_4.png]]
