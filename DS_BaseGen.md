**Inherits:** Node

**Inherited By:** ds_wfc_gen

Base class for all the stage generators.

# Description

DS_BaseGen is the parent for all the stage generator scripts in the tool/plugin Duniya Skapare. This script has been desinged in a way that every current or new stage generator algorithm scripts will need to extend from _DS_BaseGen_. That way it will be easier to keep the generators organized and having common parent. This will also help in making sure that the generator scripts can by justt dragged and dropped into other scripts that will use the generator script and it will work no matter the algorithm type. Well that is the idea for now.

# Properties
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | _is_start_setup | true |
|:--:|:--:|:--:|
| DS_BaseGrid | _grid |  |
| Array[DS_TileInfo] | _start_tiles|  |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | _counter_warning | -1 |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | _counter | -1 |

# Methods
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | _is_gen() |
|:--:|:--:|
| DS_BaseGrid |  |