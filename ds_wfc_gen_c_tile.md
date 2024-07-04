**Inherits:** [ds_wfc_base_continuous](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_base_continuous)

**Inherited By:** [ds_wfc_gen_c_tile_thread](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_c_tile_thread)

Continuous Wave Function Collapse.

# Description
_ds_wfc_gen_c_tile_ is a continuous Wave Function Collapse that creates a new tile in the grid in any coordinate. The tile creation is never ending.

# Properties
| Type | Name | Default Value |
|:--:|:--:|:--:|
| [DS_Tile[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) | [_temp_grid](#ds_tile-_temp_grid) |  |
| [int[]](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_free_edges](#int-_free_edges) |  |
| [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) | [_tile_new1](#ds_tile-_tile_new1) |  |
| [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) | [_tile_new2](#ds_tile-_tile_new2) |  |

# Methods
| Return Type | Name |
|:--:|:--:|
| [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) | [_create_tile](#ds_tile-_create_tile--ds_tile-tile-int-edge-)( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) edge ) |
| [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) | [_get_temp_tile]()( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) edge ) |

# Property Descriptions
### [DS_Tile[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) _temp_grid
A temporary grid where the newly created tiles added first for processing.
***
### [int[]](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _free_edges
An array containing the free edges of a tile. The free edges are where new tiles are added.
***
### [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) _tile_new1
Main group of tiles being created. They are also later added to the main grid
***
### [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) _tile_new2
Secondary group of tiles being created. They are later added to the [_temp_grid](). These group of tiles are used for future checks which means the main group of tiles can use these to know what their neighbours temporary type could be. This group is later added to the main grid if a new tile is requested to be created in this coordinate.
***

# Method Descriptions
### [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) _create_tile ( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) edge )
This method creates a new tile and returns it. The coordinate of the newly created tile is also set in this method.
***
### [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) _get_temp_tile ( [DS_Tile](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_Tile) tile, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) edge )
This method gets the tile from the temp grid.
***