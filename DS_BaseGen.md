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
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | _is_gen() |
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
# TODO: Give the method descriptions stubs!