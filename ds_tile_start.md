**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

Base class for storing an array of tile information that is used to set the grid tiles before generator processing

# Description
_ds_tile_start_ is the parent/base class for storing an array of tile information that is used to set the grid tiles before generator processing.

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [DS_TileInfo[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_TileInfo) | [_tiles](#ds_tileinfo-_tiles) |  |
| [DS_BaseGen](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_BaseGen) | [_generator](#ds_basegen-_generator) |  |
| [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) | [_parent_search](#node-_parent_search) |  |

# Methods
| Return Type | Name |
|:---|:---|
| [DS_BaseGen](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_BaseGen) | [_get_generator](#ds_basegen-_get_generator-)() |

# Property Descriptions
### [DS_TileInfo[]](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_TileInfo) _tiles
The property array for storing the pre-processing tile information/data.
***
### [DS_BaseGen](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_BaseGen) _generator
The generator from which certain information are taken like tile type names, number of tiles etc.
***
### [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) _parent_search
A [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) for finding the generator in the parent [Nodes](https://docs.godotengine.org/en/stable/classes/class_node.html).
***

# Method Descriptions
### [DS_BaseGen](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_BaseGen) _get_generator ()
This method searches for the generator in the parent [Nodes](https://docs.godotengine.org/en/stable/classes/class_node.html) and then returns it.

**Note:** The first generator found in the parent [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) will be returned.
***