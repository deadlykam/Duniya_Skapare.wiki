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
### 
Give description
***