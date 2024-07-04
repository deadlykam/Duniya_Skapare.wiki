**Inherits:** [DS_BaseGen](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_BaseGen)

**Inherited By:** [ds_wfc_base_continuous](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_base_continuous), [ds_wfc_gen_c_tile](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_c_tile), [ds_wfc_gen_c_tile_thread](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_c_tile_thread), [ds_wfc_gen_expand](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_expand), [ds_wfc_gen_expand_thread](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_expand_thread), [ds_wfc_gen_thread](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_thread)

Base class for all Wave Function Collapse generator objects.

# Description
_ds_wfc_gen_ is the parent/base class for all the stage generator scripts that uses Wave Function Collapse for generating stages.

# Properties
| Type | Name | Default Value |
|:--:|:--:|:--:|
| DS_WFC_Data  | [_data](#ds_wfc_data-_data) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_lock_tiles](#bool-_is_lock_tiles--true) | true |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_nuke_limit](#int-_nuke_limit---1) | 3 |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_loop_limit](#int-_loop_limit---1) | -1 |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_debug](#bool-_is_debug--false) | false |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_debug_tile_index](#bool-_is_debug_tile_index--false) | false |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_debug_tile_type](#bool-_is_debug_tile_type--false) | false |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_debug_tile_rot](#bool_is_debug_tile_rot--false) | false |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_debug_tile_coord](#bool-_is_debug_tile_coord--false) | false |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_debug_self_print](#bool-_is_debug_self_print--false) | false |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_index_start_tile](#int-_index_start_tile--0) | 0 |
| [DS_Tile[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) | [_tiles_open](#ds_tile-_tiles_open) |  |
| [DS_Tile[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) | [_tiles_closed](#ds_tile-_tiles_closed) |  |
| [DS_Tile[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) | [_tiles_search_open](#ds_tile-_tiles_search_open) |  |
| [DS_Tile[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) | [_tiles_search_closed](#ds_tile-_tiles_search_closed) |  |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [_debug_time](#float-_debug_time--10) | 1.0 |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [_debug_total_time](#float-_debug_total_time--00) | 0.0 |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_debug_nuke_counter](#int-_debug_nuke_counter--0) | 0 |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_processing](#bool-_is_processing--false) | false |

# Methods
| Return Type | Name |
|:--:|:--:|
| void | [add_tile_to_process](#void-add_tile_to_process--ds_tile-tile-)( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile ) |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [get_edge_opposite_index](#int-get_edge_opposite_index--int-index-int-size-)( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) index, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) size ) |
| void | [process_main](#void-process_main--bool-is_search-)( [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_search )
| void | [start_debug_timer](#void-start_debug_timer--const)() |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [get_debug_timer](#float-get_debug_timer--const)() |
| void | [set_processing](#void-set_processing--bool-is_enabled-)( [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_enabled ) |
| void | [reset_fail_safe](#void-reset_fail_safe-)() |
| void | [reset_gen](#void-reset_gen-)() |
| void | [reset](#void-reset-)() |
| void | [_process_grid](#void-_process_grid--bool-is_search-)( [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_search ) |
| void | [_reprocess_tile](#void-_reprocess_tile-)() |
| void | [_add_failed_tiles](#void-_add_failed_tiles-)() |
| [int[]](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_get_rules_temp_tile](#int-_get_rules_temp_tile--ds_tile-tile-int-edge-int-type-)( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) edge, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) type ) |
| [int[]](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_get_rules](#int-_get_rules--ds_tile-tile-)( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile ) |
| void | [_process_tile](#void-_process_tile--ds_tile-tile-int-rules-)( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile, [int[]](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) rules ) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_found_type](#bool-_is_found_type--ds_tile-tile-int-type-int-rot-)( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) type, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) rot ) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_valid_combination](#bool-_is_valid_combination--int-tile_rot-int-tile_type-int-edge_tile_type-int-edge_tile_rot-int-edge_index-)( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) tile_rot, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) tile_type, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) edge_tile_type, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) edge_tile_rot, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) edge_index ) |
| void | [_nuke](#void-_nuke--ds_tile-tile-int-cur-int-counter-int-ignore_edge)( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) cur, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) counter, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) ignore_edge ) |
| [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) | [_find_nearest_none_processed_tile](#ds_tile-_find_nearest_none_processed_tile--ds_tile-tile)( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile ) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_tile_processed](#bool-_is_tile_processed--ds_tile-tile-)([DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile) |
| void | [_total_successful_tiles](#void-_total_successful_tiles-)() |
| [int[]](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_convert_start_array](#int-_convert_start_array-)() |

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
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_debug_tile_rot = false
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
### void _process_tile ( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile, [int[]](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) rules )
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