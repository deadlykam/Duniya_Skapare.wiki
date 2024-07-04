**Inherits:** [ds_wfc_gen](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen)

**Inherited By:** [ds_wfc_gen_c_tile](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_c_tile) and [ds_wfc_gen_expand](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_expand)

Base class for all the continuous Wave Function Collapse generator objects.

# Description
_ds_wfc_base_continuous_ is the parent/base class for all the stage generator scripts that uses continuous Wave Function Collapse for generating stages.

# Properties
| Type | Name | Default Value |
|:--:|:--:|:--:|
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_x_min](#int-_x_min---1) | -1 |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_x_max](#int-_x_max---1) | -1 |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_y_min](#int-_y_min---1) | -1 |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_y_max](#int-_y_max---1) | -1 |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_z_min](#int-_z_min---1) | -1 |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_add_first_tile](#bool-_is_add_first_tile--false) | false |

# Property Descriptions
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _x_min = -1
The minimum x coordinate value from which new grid and tiles will be generated.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _x_max = -1
The maximum x coordinate value from which new grid and tiles will be generated.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _y_min = -1
The minimum y coordinate value from which new grid and tiles will be generated.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _y_max = -1
The maximum y coordinate value from which new grid and tiles will be generated.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _z_min = -1
The minimum z coordinate value from which new grid and tiles will be generated.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_add_first_tile = false
This flag checks if the first newly created tile has been added for processing.
***