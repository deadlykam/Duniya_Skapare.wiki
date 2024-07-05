**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

**Inherited By** [ds_grid_rect](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_grid_rect)

Base class for all the stage grid objects.

# Description
_DS_BaseGrid_ is the parent/base class for all the stage grid scripts in the tool/plugin Duniya Skapare. This script has been designed in a way that every current or new stage grid shape or algorithm scripts will need to extend from _DS_BaseGrid_. That way it will be easier to keep the grid types organized and having common parent. This will also help in making sure that the grid scripts can be just dragged and dropped into other scripts that will use the grid script and it will work no matter the different grid script, [SOLID principles](https://en.wikipedia.org/wiki/SOLID). Well that is the idea for now.

# Properties
| Type | Name | Default Value |
|:--:|:--:|:--:|

# Methods
| Return Type | Name |
|:--:|:--:|

# Property Descriptions
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _grid_x = 3
The maximum length in the x coordinate. Minimum value of `_grid_x` is `1`. Starting x coordinate value is `0`.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _grid_y = 3
The maximum length in the y coordinate. Minimum value of `_grid_y` is `1`. Starting y coordinate value is `0`.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _grid_z = 0
The maximum length in the z coordinate. Minimum value of `_grid_z` is `0`. Starting z coordinate value is `0`.

**Note:** The `_grid_z` is permanently set to `0` because at the moment `_grid_z` higher than `0` seems to cause problem in some algorithms. Once issues have been fixed `_grid_z` will be enabled again for the user to be set.
***
### [DS_Tile[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) _tiles
An array that contains all the tiles for the grid.
***

# Method Descriptions
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_grid_size_x ()
This method gets the x-axis size of the grid which is the `[_grid_x](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_BaseGrid#int-_grid_x--3)` property.
***