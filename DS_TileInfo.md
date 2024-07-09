**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

Base class for holding information/data for fixed tiles.

# Description
_DS_TileInfo_ is the parent/base class for holding fixed tile information which is tiles that needs to have certain data set to them before the generator starts processing.

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_id](#int-_id---1) | -1 |
| [DS_TileInfo[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_TileInfo) | [_data](#ds_tileinfo-_data) |  |
| [String[]](https://docs.godotengine.org/en/stable/classes/class_string.html) | [_names](#string-_names) |  |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_grid_size](#int-_grid_size---1) | -1 |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [_type_names](#string-_type_names--) | "" |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [_grid_pos_names](#string-_grid_pos_names--) | "" |

# Methods
| Return Type | Name |
|:---|:---|
| void | [set_data](#void-set_data--ds_tileinfo-data-string-names-int-grid_size-int-id-)( [DS_TileInfo[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_TileInfo) data, [String[]](https://docs.godotengine.org/en/stable/classes/class_string.html) names, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) grid_size, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) id ) |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [get_rot_value](#int-get_rot_value-)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [is_fixed](#bool-is_fixed-)() |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [get_type](#int-get_type-)() |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [get_index](#int-get_index-)() |
| void | [update_property_list](#int-get_index-)() |
| void | [_update_all_property_list](#void-_update_all_property_list-)() |

# Property Descriptions
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _id = -1
The unique id for the _DS_TileInfo_. This is mainly needed by the script [ds_tile_start](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_tile_start) to point out that _DS_TileInfo_ has been set.
***
### [DS_TileInfo[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_TileInfo) _data
An array that contains all the _DS_TileInfo_ that has been set. This is mainly needed for internal logic to check if a tile has already been given fixed data.
***
### [String[]](https://docs.godotengine.org/en/stable/classes/class_string.html) _names
An array that contains the name of all the tile type. This is needed for internal logic so that the user can select which tile type to give to the _DS_TileInfo_.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _grid_size = -1
The size of the grid.
***
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) _type_names = ""
A string that is used to show all the names of the tile types in an enum using the [_get_property_list()](https://docs.godotengine.org/en/stable/classes/class_object.html#class-object-private-method-get-property-list) method.
***
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) _grid_pos_names = ""
A string that is used to show all the tile index that have been set in an enum using the [_get_property_list()](https://docs.godotengine.org/en/stable/classes/class_object.html#class-object-private-method-get-property-list) method.
***

# Method Descriptions
### void set_data ( [DS_TileInfo[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_TileInfo) data, [String[]](https://docs.godotengine.org/en/stable/classes/class_string.html) names, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) grid_size, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) id )
This method sets the data for the _DS_TileInfo_. These data needs to be set so that enums will work in _DS_TileInfo_.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_rot_value ()
This method gets the rotation value.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_fixed ()
This method checks if the tile should be fixed or NOT.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_type ()
This method gets the type of the tile.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_index ()
This method gets the unique index of the tile.
***
### void update_property_list ()
This method updates the [_get_property_list()](https://docs.godotengine.org/en/stable/classes/class_object.html#class-object-private-method-get-property-list) method.
***
### void _update_all_property_list ()
This method updates the [_get_property_list()](https://docs.godotengine.org/en/stable/classes/class_object.html#class-object-private-method-get-property-list) method for all the _DS_TileInfo_ in the property [_data](#ds_tileinfo-_data).
***