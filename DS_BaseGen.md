**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

**Inherited By:** [ds_wfc_gen](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen)

Base class for all the stage generator objects.

# Description

_DS_BaseGen_ is the parent/base class for all the stage generator scripts in the tool/plugin Duniya Skapare. This script has been desinged in a way that every current or new stage generator algorithm scripts will need to extend from _DS_BaseGen_. That way it will be easier to keep the generators organized and having common parent. This will also help in making sure that the generator scripts can be just dragged and dropped into other scripts that will use the generator script and it will work no matter the algorithm type, [SOLID principles](https://en.wikipedia.org/wiki/SOLID). Well that is the idea for now.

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
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_gen](#ds_basegrid-_grid)() |
| [DS_BaseGrid](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_BaseGrid) | [get_grid](#ds_basegrid-get_grid-)() |
| void | [set_grid](#void-set_grid-)() |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [get_tile_index](#int-get_tile_index-ds_tile-tile)( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) tile) |
| [DS_TileInfo[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_TileInfo) | [get_start_tiles](#ds_tileinfo-get_start_tiles-)() |
| void | [add_start_tile](#void-add_start_tile-ds_tileinfo-tile)([DS_TileInfo](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_TileInfo)) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [is_tile_height_z](#bool-is_tile_height_z-int-height)( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) height) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [is_tile_height](#bool-is_tile_height-ds_tile-tile)( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile ) |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [get_start_index](#int-get_start_index--virtual)() |
| [int[]](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [get_tile_free_edges](#int-get_tile_free_edges--virtual)( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile ) |
| void | [expand_grid](#void-expand_grid-int-dir-virtual)( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) dir ) |
| void | [add_tile](#void-add_tile-ds_tile-tile-virtual)( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile ) |
| void | [add_tile_index](#void-add_tile_index-int-tile)( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) int ) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [is_start_setup](#bool-is_start_setup--const)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [is_gen_success](#bool-is_gen_success--virtual)() |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [get_process_loop](#int-get_process_loop--virtual)() |
| void | [setup](#void-setup--virtual)() |
| void | [reset](#void-reset-virtual)() |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [get_run_time](#float-get_run_time--virtual)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [is_gen_process](#bool-is_gen_process--virtual)() |
| untyped | [get_data](#untyped-get_data--virtual)() |
| untyped | [get_tile_names](#untyped-get_tile_names--virtual)() |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [get_percentage_loaded_normal](#float-get_percentage_loaded_normal--virtual)() |
| void | [print_debug_info](#void-print_debug_info--virtual)() |

# Property Descriptions
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_start_setup = true
A flag for enabling/disabling setup call for the generator. If true then the generator will start the setup process at start up. If false then the generator will NOT start the setup process at start up and will require to call the [setup()](#void-setup--virtual) method manually.
***
### [DS_BaseGrid](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_BaseGrid) _grid
A grid needed for generating the stage. The grid MUST BE a child node of the DS_BaseGen node.
***
### [DS_TileInfo[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_TileInfo) _start_tiles
A set of tiles in the grid that will be pre-defined before any algorithm can process the tiles.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _counter_warning = -1
A counter needed for finding any errors and throwing a warning. INTERNAL USAGE ONLY!
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _counter = -1
A counter needed for INTERNAL LOOPS ONLY!
***

# Method Descriptions

### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_gen ()
This method is ONLY used for duck typing check and is ONLY used for checking if the script is a generator script.

**NOTE:** This method MUST NOT be overridden.
***
### [DS_BaseGrid](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_BaseGrid) get_grid ()
This method returns the grid being used by the script. If no grid has been set then null is returned.
***
### void set_grid ()
This method loops through all the children [Nodes](https://docs.godotengine.org/en/stable/classes/class_node.html) to find the grid.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_tile_index ([DS_tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile)
This method gets the index of the given tile. It finds the index of the given tile by looping through all the tiles in the [_grid](#ds_basegrid-_grid).
***
### [DS_TileInfo[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_TileInfo) get_start_tiles ()
This method returns an array of all the tiles that have been pre-defined which is the [_start_tiles](#ds_tileinfo-_start_tiles) property.
***
### void add_start_tile ([DS_TileInfo](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_TileInfo) tile)
This method adds a pre-defined tile to the [_start_tiles](#ds_tileinfo-_start_tiles) array.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_tile_height_z ([int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) height)
This method checks if the given height value is within the height range or NOT.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_tile_height ([DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile)
This method checks if the given tile's height is within the height range or NOT.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_start_index () [virtual](## "This method should typically be overridden by the user to have any effect.")
This method returns the index of the first tile. The first tile is usually the tile that will be processed first by the algorithm.
***
### [int[]](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_tile_free_edges () [virtual](## "This method should typically be overridden by the user to have any effect.")
This method gets all the free edges of the given tile. This means that the neighbour of the given tile's edge has NOT been processed yet.
***
### void expand_grid ([int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) dir) [virtual](## "This method should typically be overridden by the user to have any effect.")
This method expands the grid in the given direction. This basically turns the stage into a never ending stage or continuous stage. The range of the direction is from 0 to 5.
UP = 0
NORTH = 1
EAST = 2
BOTTOM = 3
SOUTH = 4
WEST = 5

Giving any of the direction numbers will expand the grid.

**NOTE:** UP and BOTTOM may give weird results as they are still work in progress and requires further testing.
***
### void add_tile ([DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile) [virtual](## "This method should typically be overridden by the user to have any effect.")
This method adds new tile/s to the given tile edges' The given tile MUST have at least one free spot to add the new tile otherwise it will NOT. This method also turns the stage into a never ending stage or a continuous stage.

**NOTE:** A free spot in the edge can be a neighbour NOT set yet or a null neighbour.
***
### void add_tile_index ([int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) tile)
This method adds new tile/s to the given indexth tile edges'. The given tile MUST have at least one free spot to add the new tile otherwise it will NOT. This method also turns the stage into a never ending stage or a continuous stage.

**NOTE:** A free spot in the edge can be a neighbour NOT set yet or a null neighbour.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_start_setup () [const](## "This method has no side effects. It doesn't modify any of the instance's member variables.")
This method checks if the start setup has been enabled or disabled which is the flag [_is_start_setup](#bool-_is_start_setup--true).
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_gen_success () [virtual](## "This method should typically be overridden by the user to have any effect.")
This method checks if the generator was successful in generating a grid stage or NOT. True means was successful, false otherwise.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_process_loop () [virtual](## "This method should typically be overridden by the user to have any effect.")
This method gets the number of process loop value. The process loop is the number of loops required by the algorithm to complete generating the stage.
***
### void setup () [virtual](## "This method should typically be overridden by the user to have any effect.")
This method sets up the generator and MUST be overridden. Basically this method starts the algorithm process.
***
### void reset() [virtual](## "This method should typically be overridden by the user to have any effect.")
This method resets the generator to it's default state.

**NOTE:** All the data in the grid will be resetted which means that any process done by the method [setup()](#void-setup--virtual) will be resetted.
***
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) get_run_time () [virtual](## "This method should typically be overridden by the user to have any effect.")
This method gets the complete process time from start to finish of the generator.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_gen_process () [virtual](## "This method should typically be overridden by the user to have any effect.")
This method checks if the generator is processing or NOT. True means processing, false otherwise.
***
### Untyped get_data () [virtual](## "This method should typically be overridden by the user to have any effect.")
This method gets the data file being used by the algorithm

**NOTE:** The reason for this method being untyped is because different scripts may use different data file.
***
### Untyped get_tile_names () [virtual](## "This method should typically be overridden by the user to have any effect.")
This method gets the name of the tiles.

**NOTE:** The reason for this method being untyped is because different scripts may use different data file that contains the tile names.
***
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) get_percentage_loaded_normal () [virtual](## "This method should typically be overridden by the user to have any effect.")
This method gets the stage loaded normal value which is the percentage loaded value. Range is from 0.0 to 1.0.
***
### void print_debug_info () [virtual](## "This method should typically be overridden by the user to have any effect.")
This method prints the debug for the generator.
***