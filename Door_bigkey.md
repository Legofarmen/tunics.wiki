The door_bigkey acts a the boss entrance. The component claims a whole room (777) regardless of it's mask.

The map script needs the following snippet:

    local map, data = ...

    local door_bigkey = require 'maps/components/door/door_bigkey'

    return door_bigkey.init(map, data, 1)

The map needs a sensor named _sensor_ and a placeholder for the door named _door_open_

[[img/door_bigkey.png]]