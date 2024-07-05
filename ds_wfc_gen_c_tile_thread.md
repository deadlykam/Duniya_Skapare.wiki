**Inherits:** [ds_wfc_gen_c_tile](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_c_tile)

_ds_wfc_gen_c_tile_thread_ is the threaded class version of the script [ds_wfc_gen_c_tile](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_c_tile). It too generates stages using continuous Wave Function Collapse that creates a new tile in the grid in any coordinate by using thread. This helps by NOT freezing the application when large stages are being generated or new tiles created.

# Properties
| Type | Name | Default Value |
|:--:|:--:|:--:|
| [Thread](https://docs.godotengine.org/en/stable/classes/class_thread.html) | [_thread](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_c_tile_thread#thread-_thread) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_stop_thread](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_c_tile_thread#bool-_is_stop_thread--false) |  |

# Methods
| Return Type | Name |
|:--:|:--:|
| void | [_thread_start_setup](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_c_tile_thread#void-_thread_start_setup-)() |
| void | [_thread_start_add_tile](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_c_tile_thread#void-_thread_start_add_tile--ds_tile-tile-)( 
[DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile ) |
| void | [_thread_stop](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_c_tile_thread#void-_thread_stop-)() |

# Property Descriptions
### [Thread](https://docs.godotengine.org/en/stable/classes/class_thread.html) _thread
The thread that will run the continuous Wave Function Collapse.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_stop_thread = false
Flag to check the status of the [_thread](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_c_tile_thread#thread-_thread). `True` means the thread has stopped, `false` otherwise.
***

# Method Descriptions
### void _thread_start_setup ()
This method starts the [setup()](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_BaseGen#void-setup--virtual) method in the [_thread](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_c_tile_thread#thread-_thread).
***
### void _thread_start_add_tile ( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile )
This starts the [add_tile](#void-add_tile-ds_tile-tile-virtual)( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile ) method in the [_thread](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_c_tile_thread#thread-_thread).
***
### void _thread_stop ()
This method stops the [_thread](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_c_tile_thread#thread-_thread) and the continuous Wave Function Collapse process.
***