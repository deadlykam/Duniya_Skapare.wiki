**Inherits:** Node

**Inherited By:** ds_wfc_gen

Base class for all the stage generators.

# Description

DS_BaseGen is the parent for all the stage generator scripts in the tool/plugin Duniya Skapare. This script has been desinged in a way that every current or new stage generator algorithm scripts will need to extend from _DS_BaseGen_. That way it will be easier to keep the generators organized and having common parent. This will also help in making sure that the generator scripts can by justt dragged and dropped into other scripts that will use the generator script and it will work no matter the algorithm type. Well that is the idea for now.

# Properties
| Type | Name | Default Value |
| --- | --- | --- |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_start_setup](#bool-_is_start_setup--true) | true |
| [DS_BaseGrid](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_BaseGrid) | [_grid](#ds_basegrid-_grid) |  |
| [DS_TileInfo[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_TileInfo) | [_start_tiles](#ds_tileinfo-_start_tiles)|  |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_counter_warning](#int-_counter_warning---1) | -1 |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_counter](#int-_counter---1) | -1 |

# Methods
| Return Type | Name |
| --- | --- |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_gen()](#ds_basegrid-_grid) |
| [DS_BaseGrid](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_BaseGrid) | get_grid() |
| void | set_grid() |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | get_tile_index( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) tile) |
| [DS_TileInfo[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_TileInfo) | get_start_tiles() |
| void | add_start_tile([DS_TileInfo](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_TileInfo)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | is_tile_height_z( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) height) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | is_tile_height( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile ) |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | get_start_index() |
| [int[]](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | get_tile_free_edges( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile ) |
| void | expand_grid( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) dir ) |
| void | add_tile( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile ) |
| void | add_tile_index( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) int ) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | is_start_setup() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | is_gen_success() |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | get_process_loop() |
| void | setup() |
| void | reset() |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | get_run_time() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | is_gen_process() |
| untyped | get_data() |
| untyped | get_tile_names() |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | get_percentage_loaded_normal() |
| void | print_debug_info() |

# Property Descriptions
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_start_setup = true
A flag for enabling/disabling setup call for the generator. If true then the generator will start the setup process at start up. If false then the generator will NOT start the setup process at start up and will require to call the setup() method manually.
***
### [DS_BaseGrid](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_BaseGrid) _grid
***
### [DS_TileInfo[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_TileInfo) _start_tiles
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _counter_warning = -1
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _counter = -1
***

# Method Descriptions

### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_gen ()
Give description
***
### [DS_BaseGrid](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_BaseGrid) get_grid ()
Give description
***
### void set_grid ()
Give description
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_tile_index ([DS_tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile)
Give description
***
### [DS_TileInfo[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_TileInfo) get_start_tiles ()
Give description
***
### void add_start_tile ([DS_TileInfo](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_TileInfo) tile)
Give description
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_tile_height_z ([int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) height)
Give description
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_tile_height ([DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile)
Give description
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_start_index () [virtual](## "This method should typically be overridden by the user to have any effect.")
Give description
***
### [int[]](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_tile_free_edges () [virtual](## "This method should typically be overridden by the user to have any effect.")
Give description
***
### void expand_grid ([int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) dir) [virtual](## "This method should typically be overridden by the user to have any effect.")
Give description
***
### void add_tile ([DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile) [virtual](## "This method should typically be overridden by the user to have any effect.")
Give description
***
### void add_tile_index ([int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) tile)
Give description
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_start_setup () [const](## "This method has no side effects. It doesn't modify any of the instance's member variables.")
Give description
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_gen_success () [virtual](## "This method should typically be overridden by the user to have any effect.")
Give description
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_process_loop () [virtual](## "This method should typically be overridden by the user to have any effect.")
Give description
***
### void setup () [virtual](## "This method should typically be overridden by the user to have any effect.")
Give description
***
### void reset() [virtual](## "This method should typically be overridden by the user to have any effect.")
Give description
***
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) get_run_time () [virtual](## "This method should typically be overridden by the user to have any effect.")
Give description
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_gen_process () [virtual](## "This method should typically be overridden by the user to have any effect.")
Give description
***
### Untyped get_data () [virtual](## "This method should typically be overridden by the user to have any effect.")
Give description
***
### Untyped get_tile_names () [virtual](## "This method should typically be overridden by the user to have any effect.")
Give description
***
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) get_percentage_loaded_normal () [virtual](## "This method should typically be overridden by the user to have any effect.")
Give description
***
### void print_debug_info () [virtual](## "This method should typically be overridden by the user to have any effect.")
Give description
***