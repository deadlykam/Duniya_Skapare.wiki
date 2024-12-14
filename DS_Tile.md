Base class for all the tile objects.

# Description
[DS_Tile](https://github.com/deadlykam/Duniya_Skapare/blob/cece2b372de50c1c7d76934fd7c34b03db886d81/addons/kamran_wali/duniya_skapare/scripts/grids/ds_tile.gd) is the base tile class for the tool/plugin Duniya Skapare. The _DS_Tile_ contains the visual data for the tile. Basically it contains the data where it tells the tile what type of 3D model to load, what it's rotation should be etc.

# Properties
| Type | Name | Defaul Value |
|:---|:---|:---|
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_ROT_EDGE_SIZE](#int-_rot_edge_size--4) | 4 |
| [Quaternion](https://docs.godotengine.org/en/stable/classes/class_quaternion.html) | [_QUAT_0](#quaternion-_quat_0) |  |
| [Quaternion](https://docs.godotengine.org/en/stable/classes/class_quaternion.html) | [_QUAT_90](#quaternion-_quat_90) |  |
| [Quaternion](https://docs.godotengine.org/en/stable/classes/class_quaternion.html) | [_QUAT_180](#quaternion-_quat_180) |  |
| [Quaternion](https://docs.godotengine.org/en/stable/classes/class_quaternion.html) | [_QUAT_270](#quaternion-_quat_270) |  |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_tile_type](#int-_tile_type---1) | -1 |
| [DS_Tile[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) | [_data_edges](#ds_tile-_data_edges) |  |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_rot_value](#int-_rot_value--0) | 0 |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_fixed](#bool-_is_fixed--false) | false |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_fixed_actual](#bool-_is_fixed_actual--false) | false |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_x](#int-_x--0) | 0 |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_y](#int-_y--0) | 0 |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_z](#int-_z--0) | 0 |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_index](#int-_index---1) | -1 |

# Methods
| Return Type | Name |
|:---|:---|
| void | [reset](#int-_x--0)() |
| void | [reset_hard](#int-_x--0) |
| void | [set_index](#void-set_index--int-index-)( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) index ) |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [get_index](#int-get_index-)() |
| void | [set_is_fixed](#void-set_is_fixed--bool-is_fix-)( [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_fix ) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [is_fixed](#bool-is_fixed-)() |
| void | [set_is_fixed_actual](#void-set_is_fixed_actual--bool-is_fix_actual-)( [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_fix_actual ) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [is_fixed_actual](#bool-is_fixed_actual-)() |
| void | [set_tile_type](#void-set_tile_type--int-tile_type-)( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) tile_type ) |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [get_tile_type](#int-get_tile_type-)() |
| void | [set_edge](#void-set_edge--ds_tile-tile-int-index-)( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) index ) |
| [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) | [get_edge](#ds_tile-get_edge--int-index-)( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) index ) |
| [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) | [get_rotational_edge](#ds_tile-get_rotational_edge--int-index-)( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) index ) |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [get_edge_size](#int-get_edge_size-)() |
| void | [set_up](#void-set_up--ds_tile-up-)( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) up ) |
| [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) | [get_up](#ds_tile-get_up-)() |
| void | [set_north](#void-set_north--ds_tile-north-)( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) north ) |
| [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) | [get_north](#ds_tile-get_north-)() |
| void | [set_east](#void-set_east--ds_tile-east-)( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) east ) |
| [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) | [get_east](#ds_tile-get_east-)() |
| void | [set_bottom](#void-set_bottom--ds_tile-bottom-)( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) bottom ) |
| [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) | [get_bottom](#ds_tile-get_bottom-)() |
| void | [set_south](#void-set_south--ds_tile-south-)( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) south ) |
| [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) | [get_south](#ds_tile-get_south-)() |
| void | [set_west](#void-set_west--ds_tile-west-)( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) west ) |
| [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) | [get_west](#ds_tile-get_west-)() |
| [Quaternion](https://docs.godotengine.org/en/stable/classes/class_quaternion.html) | [get_tile_rotation_quat](#quaternion-get_tile_rotation_quat-)() |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [get_tile_rotation_radian](#float-get_tile_rotation_radian-)() |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [get_tile_rotation_degree](#float-get_tile_rotation_degree-)() |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [get_tile_rotation](#float-get_tile_rotation-)() |
| void | [set_tile_rotation_value](#void-set_tile_rotation_value--int-rot_value-)( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) rot_value ) |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [get_tile_rotation_value](#int-get_tile_rotation_value-)() |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [get_rotational_edge_index](#int-get_rotational_edge_index--int-index-)( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) index ) |
| void | [set_coord](#void-set_coord--int-x-int-y-int-z-)( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) x, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) y, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) z ) |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [get_x](#int-get_x-)() |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [get_y](#int-get_y-)() |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [get_z](#int-get_z-)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [is_coord_match](#bool-is_coord_match--ds_tile-tile-)( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile ) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [is_coord_match_x_y_z](#bool-is_coord_match_x_y_z--int-x-int-y-int-z-)( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) x, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) y, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) z ) |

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
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _index = -1
This is the index of the tile. The index is set by [DS_BaseGrid](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_BaseGrid). It is recommended NOT to set the index of the tile by the user.
***

# Method Descriptions
### void reset ()
This method resets the necessary values required for the generator to work with certain data again.

**Note:** For now [_is_fixed](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile#bool-_is_fixed--false) is NOT resetted when calling this method.
***
### void reset_hard ()
This method does a hard reset which will reset all the values to its default state.

**Note:** This method MUST NOT be called during the generator processing otherwise will give wrong results. Call this method ONLY if you want to disregard the given information/data for generating the stage world.
***
### void set_index ( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) index )
This method sets the index of the tile. It is recommended NOT to set the index of the tile manually or by the user.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_index ()
This method returns the index of the tile.
***
### void set_is_fixed ( [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_fix )
This method sets if the tile should be fixed or NOT, meaning if the tile should be locked. This will set both the [_is_fixed](#bool-_is_fixed--false) and [_is_fixed_actual](#bool-_is_fixed_actual--false) properties to the given parameter `is_fix`. When `is_fix` is `true` the tile will be fixed/locked permanently, `false` otherwise.

**Note:** Make sure the tile type is set manually if the tile is fixed/locked otherwise the generator will NOT be able to set the tile type because the tile will be permanently locked/fixed.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_fixed ()
This method checks if the tile is permanently fixed or NOT. It checks the flag status of the property [_is_fixed](#bool-_is_fixed--false). `True` means the tile is permanently locked, `false` otherwise.
***
### void set_is_fixed_actual ( [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_fix_actual )
This method sets if the tils should be temporarily fixed or NOT, meaning if the tilw should be temporarily locked. This will set [_is_fixed_actual](#bool-_is_fixed_actual--false) property to the given parameter `is_fix_actual`. When `is_fix_actual` is `true` the tile will be temporarily fixed/locked, `false` otherwise.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_fixed_actual ()
This method checks if the tile is temporarily fixed/locked or NOT. It checks the flag status of the property [_is_fixed_actual](#bool-_is_fixed_actual--false). `True` means the tile is temporarily locked, `false` otherwise.
***
### void set_tile_type ( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) tile_type )
This method sets the tile type property [_tile_type](#int-_tile_type---1) to the given `tile_type` parameter.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_tile_type ()
This method gets the [_tile_type](#int-_tile_type---1) value of the tile.
***
### void set_edge ( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) index )
This method sets the linked/neighbour tile `index` to the given `tile` parameter.

When `index` is 0 then `UP` linked/neighbour/edge tile will be set.

When `index` is 1 then `NORTH` linked/neighbour/edge tile will be set.

When `index` is 2 then `EAST` linked/neighbour/edge tile will be set.

When `index` is 3 then `BOTTOM` linked/neighbour/edge tile will be set.

When `index` is 4 then `SOUTH` linked/neighbour/edge tile will be set.

When `index` is 5 then `WEST` linked/neighbour/edge tile will be set.

**Note:** If the linked/neighbour/edge tile is null then a `Null Pointer` exception will be thrown.
***
### [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) get_edge ( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) index )
This method gets the `index` linked/neighbour/edge tile.

When `index` is 0 then `UP` linked/neighbour/edge tile will be returned.

When `index` is 1 then `NORTH` linked/neighbour/edge tile will be returned.

When `index` is 2 then `EAST` linked/neighbour/edge tile will be returned.

When `index` is 3 then `BOTTOM` linked/neighbour/edge tile will be returned.

When `index` is 4 then `SOUTH` linked/neighbour/edge tile will be returned.

When `index` is 5 then `WEST` linked/neighbour/edge tile will be returned.
***
### [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) get_rotational_edge ( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) index )
This method get the linked/neighbour/edge `index` tile after rotating the current tile. This is because after rotating the tile the `NORTH`, `EAST`, `SOUTH` and `WEST` neighbours edges' changes. This method then gets the actual edge tile.

For example, when the tile is NOT rotated then the `NORTH` neighbour is in index `1`, `EAST` neighbour is in index `2`, `SOUTH` neighbour is in index `4` and `WEST` neighbour is in index `5`. After rotating the tile once that is rotating the tile `90` degrees then the `NORTH` neighbour has been shifted to the index `2`, `EAST` neighbour has been shifted to index `4`, `SOUTH` neighbour has been shifted to index `5` and `WEST` neighbour has been shifted to index `1`.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_edge_size ()
This method gets the number of linked/neighbour/edge tiles that can be stored. At the moment the size is 6 because the edges available are `UP`, `NORTH`, `EAST`, `BOTTOM`, `SOUTH` and `WEST`.
***
### void set_up ( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) up )
This method sets the `UP` linked/neighbour/edge tile with the given `up` parameter.
***
### [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) get_up ()
This method returns the `UP` linked/neighbour/edge tile which is `_data_edges[0]`.
***
### void set_north ( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) north )
This method sets the `NORTH` linked/neighbour/edge tile with the given `north` parameter.
***
### [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) get_north ()
This method returns the `NORTH` linked/neighbour/edge tile which is `_data_edges[1]`.
***
### void set_east ( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) east )
This method sets the `EAST` linked/neighbour/edge tile with the given `east` parameter.
***
### [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) get_east ()
This method returns the `EAST` linked/neighbour/edge tile which is `_data_edges[2]`.
***
### void set_bottom ( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) bottom )
This method sets the `BOTTOM` linked/neighbour/edge tile with the given `bottom` parameter.
***
### [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) get_bottom ()
This method returns the `BOTTOM` linked/neighbour/edge tile which is `_data_edges[3]`.
***
### void set_south ( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) south )
This method sets the `SOUTH` linked/neighbour/edge tile with the given `south` parameter.
***
### [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) get_south ()
This method returns the `SOUTH` linked/neighbour/edge tile which is `_data_edges[4]`.
***
### void set_west ( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) west )
This method sets the `WEST` linked/neighbour/edge tile with the given `west` parameter.
***
### [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) get_west ()
This method returns the `WEST` linked/neighbour/edge tile which is `_data_edges[5]`.
***
### [Quaternion](https://docs.godotengine.org/en/stable/classes/class_quaternion.html) get_tile_rotation_quat ()
This method gets the [Quaternion](https://docs.godotengine.org/en/stable/classes/class_quaternion.html) rotation of the tile.
***
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) get_tile_rotation_radian ()
This method gets radian rotation of the tile.
***
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) get_tile_rotation_degree ()
This method gets the rotation degree of the tile.
***
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) get_tile_rotation ()
This method gets the rotation of the tile in degrees. Call this method for debugging ONLY. It is recommended to call the [get_tile_rotation_quat()](#quaternion-get_tile_rotation_quat-) which is best for rotating tiles or [get_tile_rotation_radian()](#float-get_tile_rotation_radian-) and [get_tile_rotation_degree()](#float-get_tile_rotation_degree-) which are the second best option.

**Note:** Using this method for 3D model rotation will give weird results. Please call the recommended methods as mentioned.
***
### void set_tile_rotation_value ( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) rot_value )
This method sets the rotation value [_rot_value](#int-_rot_value--0) with the given `rot_value` parameter. The range of `rot_value` should be from 0 to [_ROT_EDGE_SIZE](#int-_rot_edge_size--4).
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_tile_rotation_value ()
This method gets the rotation value [_rot_value](#int-_rot_value--0) of the tile.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_rotational_edge_index ( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) index )
This method gets the correct linked/neighbour/edge tile's `index` after rotating the current tile.

For example, when the tile is NOT rotated then the `NORTH` neighbour is in index `1`, `EAST` neighbour is in index `2`, `SOUTH` neighbour is in index `4` and `WEST` neighbour is in index `5`. After rotating the tile once that is rotating the tile `90` degrees then the `NORTH` neighbour has been shifted to the index `2`, `EAST` neighbour has been shifted to index `4`, `SOUTH` neighbour has been shifted to index `5` and `WEST` neighbour has been shifted to index `1`.
***
### void set_coord ( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) x, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) y, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) z )
This method sets the coordinate of the tile with the given `x`, `y` and `z` value.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_x ()
This method returns the [_x](#int-_x--0) coordinate of the tile.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_y ()
This method returns the [_y](#int-_y--0) coordinate of the tile.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_z ()
This method returns the [_z](#int-_z--0) coordinate of the tile.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_coord_match ( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile )
This method checks if the given `tile` coordinate matches with the current tile's coordinate. `True` means the tile matches, `false` otherwise.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_coord_match_x_y_z ( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) x, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) y, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) z )
This method checks if the given coordinates `x`, `y` and `z` matches with the current tile's coordinate. `True` means the tile matches, `false` otherwise.
***