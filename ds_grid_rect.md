**Inherits:** [DS_BaseGrid](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_BaseGrid#bool-_is_grid-)

This class creates a rectangular or cuboid grid.

# Description
The [ds_grid_rect](https://github.com/deadlykam/Duniya_Skapare/blob/3fda8c49388cca5f36c2fae4244e5355a947939c/addons/kamran_wali/duniya_skapare/scripts/grids/ds_grid_rect.gd) creates a rectangular or cuboid grid worlds.

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_custom_coord_x](#int-_custom_coord_x--0) | 0 |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_custom_coord_y](#int-_custom_coord_y--0) | 0 |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_custom_coord_z](#int-_custom_coord_z--0) | 0 |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [_debug_print](#string-_debug_print--) | "" |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_first_element](#bool-_is_first_element--false) | false |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_has_element](#bool-_has_element--false) | false |

# Property Descriptions
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _custom_coord_x = 0
The custom and starting co-ordiante for x axis. By default it starts from the 0th point.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _custom_coord_y = 0
Ths custom and starting co-ordinate for y axis. By default it starts from the 0th point.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _custom_coord_z = 0
Ths custom and starting co-ordinate for z axis. By default it starts from the 0th point.

**Note:** The z-axis does NOT work for now as height has NOT been implemented yet in the current plugin.
***
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) _debug_print = ""
This property stores and returns the debug information.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_first_element = false
This property checks for the first element in the grid.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _has_element = false
This property is used to check if the tile contains an element.
***