**Inherits:** [ds_wfc_gen](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen)

# Description
_ds_wfc_gen_thread_ is the threaded class version of the script [ds_wfc_gen](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen). It too generates stages using Wave Function Collapse but by using thread. This helps by NOT freezing the application when large stages are being generated.

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [Thread](https://docs.godotengine.org/en/stable/classes/class_thread.html) | [_thread](#thread-_thread) |  |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_stop_thread](#bool-_is_stop_thread--false)| false |

# Methods
| Return Type | Name |
|:---|:---|
| void | [_thread_start](#void-_thread_start-)() |
| void | [_thread_stop](#void-_thread_stop-)() |

# Property Descriptions
### [Thread](https://docs.godotengine.org/en/stable/classes/class_thread.html) _thread
The thread that will run the Wave Function Collapse.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_stop_thread = false
Flag to check the status of the [_thread](#thread-_thread). `True` means the thread has stopped, `false` otherwise.
***
# Method Descriptions
### void _thread_start ()
This method starts the [_thread](#thread-_thread) and the Wave Function Collapse process.
***
### void _thread_stop ()
This method stops the [_thread](#thread-_thread) and the Wave Function Collapse process.
***