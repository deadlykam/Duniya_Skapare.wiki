Base class for all the tile objects.

# Description
_DS_Tile_ is the base tile class for the tool/plugin Duniya Skapare. The _DS_Tile_ contains the visual data for the tile. Basically it contains the data where it tells the tile what type of 3D model to load, what it's rotation should be etc.

# Properties
| Type | Name | Defaul Value |
|:---|:---|:---|

# Methods
| Return Type | Name |
|:---|:---|

# Property Descriptions
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _ROT_EDGE_SIZE = 4
The maximum edge size for rotation. It has a constant value of `4` because for now the tiles are only rotated on the y axis 4 times which are 0, 90, 180 and 270 clockwise.
***
### [Quaternion](https://docs.godotengine.org/en/stable/classes/class_quaternion.html) _QUAT_0
A constant quaternion with a y axis rotation of `0` degrees. This constant is needed for sending back the correct rotational value when setting up the tile models.
***
### [Quaternion](https://docs.godotengine.org/en/stable/classes/class_quaternion.html) _QUAT_90
A constant quaternion with a y axis rotation of `90` degrees. This constant is needed for sending back the correct rotational value when setting up the tile models.
***
### [Quaternion](https://docs.godotengine.org/en/stable/classes/class_quaternion.html) _QUAT_180
A constant quaternion with a y axis rotation of `180` degrees. This constant is needed for sending back the correct rotational value when setting up the tile models.
***
### [Quaternion](https://docs.godotengine.org/en/stable/classes/class_quaternion.html) _QUAT_270
A constant quaternion with a y axis rotation of `270` degrees. This constant is needed for sending back the correct rotational value when setting up the tile models.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _tile_type = -1
The tile type of the tile object. Default is `-1` which means the tile has NOT been set.
***
### [DS_Tile[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) _data_edges
An array of tiles that contains the linked neighbouring tiles. For now a _DS_Tile_ will have a maximum neighbour of 6 which means `_data_edges` array size of 6.

`_data_edges[0]` is UP neighbour.

`_data_edges[1]` is NORTH neighbour.

`_data_edges[2]` is EAST neighbour.

`_data_edges[3]` is BOTTOM neighbour.

`_data_edges[4]` is SOUTH neighbour.

`_data_edges[5]` is WEST neighbour.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _rot_value = 0
The rotational value of the tile which is the _DS_Tile_'s rotation. For now the range of `_rot_value` is from 0 to 3.

When `_rot_value` is 0 it means 0 degrees.

When `_rot_value` is 1 it means 90 degrees.

When `_rot_value` is 2 it means 180 degrees.

When `_rot_value` is 3 it means 270 degrees.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_fixed = false
This flag permanently locks the tile to its given information/data which means the tile type, rotation etc are fixed and can NOT be changed. The `_is_fixed` flag makes sure that the tile's data are NOT overwritten and preserves them. When `_is_fixed` is `true` it means the _DS_Tile_ is locked, `false` otherwise.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_fixed_actual = false
This flag temporarily locks the tile to its given information/data which means the tile type, rotation etc are temporarily fixed. This allows certain tiles NOT to be changed at certain points if needed. When `_is_fixed_actual` is `true` it means the _DS_Tile_ is locked, `false` otherwise.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _x = 0
The x coordinate value.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _y = 0
The y coordinate value.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _z = 0
The z coordinate value.
***

# Method Descriptions
### void reset ()
This method resets the necessary values required for the generator to work with certain data again.

**Note:** For now [_is_fixed](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile#bool-_is_fixed--false) is NOT resetted when calling this method.
***