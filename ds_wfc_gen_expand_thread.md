**Inherits:** [ds_wfc_gen_expand](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_expand)

# Description
_ds_wfc_gen_expand_thread_ is the threaded class version of the script [ds_wfc_gen_expand](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_expand). It too generates stages using continuous Wave Function Collapse that expands the grid by using thread. This helps by NOT freezing the application when large stages are being generated or expanded.

# Properties
| Type | Name | Default Value |
|:--:|:--:|:--:|

# Methods
| Return Type | Name |
|:--:|:--:|

# Property Descriptions
### [Thread](https://docs.godotengine.org/en/stable/classes/class_thread.html) _thread
The thread that will run the continuous Wave Function Collapse.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_stop_thread = false
Flag to check the status of the [_thread](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_expand_thread#thread-_thread). True means the thread has stopped, false otherwise.
***

# Method Descriptions
### void _thread_start_setup ()
Give description
***
### void _thread_start_expand_grid ( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) dir )
Give description
***
### void _thread_stop ()
Give description
***