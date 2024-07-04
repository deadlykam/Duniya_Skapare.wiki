**Inherits:** [DS_BaseGen](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_BaseGen)

**Inherited By:** [ds_wfc_base_continuous](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_base_continuous), [ds_wfc_gen_c_tile](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_c_tile), [ds_wfc_gen_c_tile_thread](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_c_tile_thread), [ds_wfc_gen_expand](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_expand), [ds_wfc_gen_expand_thread](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_expand_thread), [ds_wfc_gen_thread](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_thread)

Base class for all Wave Function Collapse generator objects.

# Description
_ds_wfc_gen_ is the parent/base class for all the stage generator scripts that uses Wave Function Collapse for generating stages.

# Properties

# Methods

# Property Descriptions
### DS_WFC_Data _data
Give description
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_lock_tiles = true
Give description
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _nuke_range = 3
Give description
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _nuke_limit = -1
Give description
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _loop_limit = -1
Give description
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_debug = false
Give description
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_debug_tile_index = false
Give description
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_debug_tile_type = false
Give description
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool)_is_debug_tile_rot = false
Give description
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_debug_tile_coord = false
Give description
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_debug_self_print = false
Give description
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _index_start_tile = 0
Give description
***
### [DS_Tile[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) _tiles_open
Give description
***
### [DS_Tile[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) _tiles_closed
Give description
***
### [DS_Tile[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) _tiles_search_open
Give description
***
### [DS_Tile[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) _tiles_search_closed
Give description
***
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) _debug_time = 1.0
Give description
***
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) _debug_total_time = 0.0
Give description
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _debug_nuke_counter = 0
Give description
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_processing = false
Give description
***

# Method Descriptions
### void add_tile_to_process ( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile )
Give description
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_edge_opposite_index ( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) index, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) size )
Give description
***
### void process_main ( [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_search )
Give description
***
### void start_debug_timer () [const](## "This method has no side effects. It doesn't modify any of the instance's member variables.")
Give description
***
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) get_debug_timer () [const](## "This method has no side effects. It doesn't modify any of the instance's member variables.")
Give description
***
### void set_processing ( [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_enabled )
Give description
***
### void reset_fail_safe ()
Give description
***
### void reset_gen ()
Give description
***
### void reset ()
Give description
***
### void _process_grid ( [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_search )
Give description
***
### void _reprocess_tile ()
Give description
***
### void _add_failed_tiles ()
Give description
***
### [int[]](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _get_rules_temp_tile ( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) edge, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) type )
Give description
***
### [int[]](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _get_rules ( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile )
Give description
***
### void _process_tile ( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile, int[]](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) rules )
Give description
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_found_type ( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) type, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) rot )
Give description
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_valid_combination ( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) tile_rot, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) tile_type, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) edge_tile_type, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) edge_tile_rot, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) edge_index )
Give description
***
### void _nuke ( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) cur, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) counter, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) ignore_edge)
Give description
***
### [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) _find_nearest_none_processed_tile ( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile)
Give description
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_tile_processed ( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile )
Give description
***
### void _total_successful_tiles ()
Give description
***
### [int[]](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _convert_start_array ()
Give description
***