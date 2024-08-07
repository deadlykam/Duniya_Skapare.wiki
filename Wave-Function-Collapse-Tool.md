# Table of Contents:
- [Description](#description)
- [Wave Function Collapse Tool](#wave-function-collapse-tool)
  - [WFC Settings](#1-wfc-settings)
  - [Tile Rules](#2-tile-rules)
  - [Invalid Combos](#3-invalid-combos)
- [Wave Function Collapse Scripts](#wave-function-collapse-scripts)
  - [Simple Wave Function Collapse](#1-simple-wave-function-collapse)
  - [Expand Wave Function Collapse](#2-expand-wave-function-collapse)
  - [Continuous Tile Wave Function Collapse](#3-continuous-tile-wave-function-collapse)
- [Tutorials](#tutorials)

# Description
Let me give a brief explanation of Wave Function Collapse. Wave Function Collapse or WFC is a constraint based algorithm that can be used to generate anything for example images, 2D stages, 3D stages etc. Basically that means the algorithm uses a set of rules to generate the desired result. In this tool we are going to use WFC to generate stages.
# Wave Function Collapse Tool:
| ![WFC_UI_1.png](https://imgur.com/fkUBzdn.png) | ![WFC_UI_2.png](https://imgur.com/ybsQrBB.png) | ![WFC_UI_3.png](https://imgur.com/z9fg8P7.png) |
|:--:|:--:|:--:| 
| *Fig 1a: Wave Function Collapse Tool: WFC Settings* | *Fig 1b: Wave Function Collapse Tool: Tile Rules* | *Fig 1c: Wave Function Collapse Tool: Invalid Combos* |

After [installation](https://github.com/deadlykam/Duniya_Skapare/tree/features-a-readme_update?tab=readme-ov-file#installation) the Wave Function Collapse Tool can be opened by clicking the _AssetLib_ then clicking the _Plugins_ button. This will open up the plugin window. There just enable the **DS Wave Function Collapse** and this will open up Wave Function Collapse tool and dock it. The tool has 3 tabs which are _WFC Settings_, _Tile Rules_ and _Invalid Combos_. I will explain them all below.
## 1. WFC Settings:
| ![WFC_UI_1.png](https://imgur.com/G8Z0SmK.png) | 
|:--:| 
| *Fig 2a: Wave Function Collapse Tool: WFC Settings* |

The purpose of the _WFC Settings_ tab is to set the number of tiles that is going to be used and to name each tile. The _default_ WFC file will be selected when you open up the tool for the first time. It is recommended to create a new WFC file and use that for your project. I will explain what each part does in the _WFC Settings_ tab with the help of _Fig 2a_.

- **a.** _File Name_ - This is the file name of the current data being used. When the tool starts for the first time then the default WFC file is select and in this case it is showing the name of the default file.
- **b.** _Save_ - The _Save_ button will save any changes made to the data file. Changes can be done in any of the tab and will save all of the changes in all the tabs.
- **c.** _Number of Tiles_ - This number indicates how many tiles are going to be used in the WFC. Minimum amount is 1.
- **d.** _Tile Name_ - This is where you can give the names for the tiles.
- **e.** _New_ - The _New_ button will pop up a new window that will allow you to create a new WFC file. In the _Path_ field give the full folder location where you want to save the new WFC file. You can get the full folder location by selecting the folder in the _FileSystem_ and then pressing _ctrl + shift + c_. In the _Name_ filed you must give the name of the WFC file. Once everything is set then press the _Save_ button and a new WFC File will be created and the newly created WFC file will be loaded.
- **f.** _Load_ - The _Load_ button will pop up a new window that will allow you to load any WFC files. In the _Path_ field give the full WFC file location. You can get the full file location by selecting the WFC file in the _FileSystem_ and then pressing _ctrl + shift + c_. Once everythign is set then press the _Load_ button. The selected WFC file will be loaded.
- **g.** _Reset_ - The _Reset_ button will reset the currently loaded WFC file to it's default state. This means there will be only 1 tile with a default name and all the rules and invalid combos will be removed. Be caution when pressing this button.
- **h.** _Ok_ - This will update the _Number of Tiles_ value to the newly given value.
## 2. Tile Rules:
| ![WFC_UI_2.png](https://imgur.com/crgM5DG.png) | ![WFC_UI_2.png](https://imgur.com/RsTGtAv.png) | ![WFC_UI_2.png](https://imgur.com/OJMflA3.png) |
|:--:|:--:|:--:|
| *Fig 3a: Wave Function Collapse Tool: Tile Rules* | *Fig 3b: Top Down View of Tile Model in Blender* | *Fig 3c: Top Down View of Tile Model in Godot* |

The purpose of the _Tile Rules_ tab is to set the rules for each tile. This will tell the WFC how to generate a stage using the rules. I will explain what each part does in the _Tile Rules_ tab with the help of _Fig 3a, Fig 3b and Fig 3c_.

- **a.** _Tile_ - Here you can select the tile you want to work with. Clicking on the drop down menu will reveal all the tiles created in the [WFC Settings Tab](#1-wfc-settings). The post-fix number of the tile name is the index number of the tile. So if you named your 0th tile Ground then the tile name will be _(0) Ground_. The reason for adding this post-fix index number is to help you further if you are using numbers to create the rules.
- **b.** _Add_ - The _Add_ button will add one or multiple rules to the selected _Tile_. When another tile or multiple tiles are selected from the list and the _Add_ button is pressed then those selected tiles are added as rules for the given edge. Once a rule has been added it will be highlighted in green colour. If you see image _Fig 3a_ you will see that the _North_ edge has ground, corner1 and corner2 rules added which means for the _Tile_ Ground it's north edge can have the tiles ground, corner1 and corner2.
- **c.** _Remove_ - The _Remove_ button will remove one or multiple rules from the selected _Tile_. When selecting any added rules from the list, which are the green highlighted rules, and then clicking the _Remove_ button will remove those rules and they will be highlighted back to red.
- **d.** _Edge_ - These are the edges of a tile. Each tile has 6 edges for now. Up, North, East, Bottom, South and West. Their index representations are 0, 1, 2, 3, 4 and 5 respectively. The Up and Bottom edges are still work in progress and will NOT work in the current version but later down the line hopefully I will get it done. You will also notice that each edge has a pre-fix coordinate direction. Up is +y direction in Godot, North is -z direction in Godot, East is +x direction in Godot, Bottom is -y direction in Godot, South is +z direction in Godot and West is -x direction in Godot. The reason for adding the direction representation of each edges is because then you will know which edge is in which side in Godot once importing from Blender or other 3D modeling software. If you see _Fig 3c_ then you will see that the North is on the -z direction, East is on the +x direction, South is on the +z direction and West is on the -x. So using these edge representations we can now know how the rules should be applied for the _Tile_. Also _Fig 3b_ shows how the edges are represented in Blender3D which is NOT same as Godot.
- **e.** _Added Rule_ - The green highlighted tile in the list indicates that the rule has been added for an edge for the _Tile_.
- **f.** _Removed Rule_ - The red highlighted tile in the list indicates that the rule has been removed for an edge for the _Tile_. By default newly added tiles will NOT have any rules added.
## 3. Invalid Combos:
| ![WFC_UI_1.png](https://imgur.com/skzVbWv.png) | 
|:--:| 
| *Fig 4a: Wave Function Collapse Tool: Invalid Combos* |

The task of the _Invalid Combos_ is to tell the WFC that certain combinations should be ignored in the given rules. So while generating the stage the WFC will look for these combinations amongst the tiles and mark them as invalid or wrong. I will explain what each part does in the _Invalid Combos_ tab with the help of _Fig 4a_.

- **a.** _Tile_ - Here you can select the tile you want to work with. Clicking on the drop down menu will reveal all the tiles created in the [WFC Settings Tab](#1-wfc-settings). The post_fix number of the tile name is the index number of the tile. So if you named your 0th tile Ground then the tile name will be _(0) Ground_. The reason for adding this post-fix index number is to help you further if you are using numbers to create the rules.
- **b.** _Invalid Combo List_ - This list contains all the invalid combinations add to the WFC. It is shown as the invalid combination. You can select the indiviual rules by clicking them and then you can either update them or delete them.
- **c.** _Self Rotation_ - This input indicates what must be the rotation of the current _Tile_ selected for the invalid combination rule. Clicking it will reveal the 4 rotation types which are 0, 90, 180 and 270 degree.
- **d.** _Edge_ - This input indicates in which edge of the current _Tile_ selected should the invalid combination rule apply. Clicking it will reveal the 6 edge types which are UP, NORTH, EAST, BOTTOM, SOUTH and WEST.
- **e.** _Type_ - This input indicates which tile type of the current _Tile_ selected should the invalid combination rule apply. Clicking it will reveal only the tiles the current _Tile_ have rules for and NOT all the tiles in the WFC.
- **f.** _Rotation_ - This input indicates what must be the rotation of the _Type_ selected for the invalid combination rule. Clicking it will reveal the 4 rotation types which are 0, 90, 180 and 270 degree.
- **g.** _Multiple_ - This flag indicates if the given invalid combination rule should be applied to only 1 rotation or more. If the flag is kept false then only the current combination given will be the invalid combination rule. If the flag is true then the WFC will look for multiple rotations of the _Tile_ that matches this invalid combination rule. This will allow you to set one invalid rule that covers for all the rotations.
- **h.** _ADD_ - The _ADD_ button will add an invalid combination rule. The added rule will be shown in the invalid combo list, **b.**. If a similar rule is given then it will NOT be added but instead will highlight the already added rule in the invalid combo list, **b.**.
- **i.** _UPDATE_ - The _UPDATE_ button will update a selected invalid combination rule. The button will ONLY be shown when an invalid combination rule has been selected. When the _UPDATE_ button is clicked then another window will pop up which will allow you to update the invalid combination rule.
- **j.** _DESELECT_ - The _DESELECT_ button will only deselect the currently selected invalid combination rule. The button will ONLY be shown when an invalid combination rule has been selected.
- **k.** _REMOVE_ - The _REMOVE_ button will remove the selected individual combination rule. The button will ONLY be shown when an invalid combination rule has been selected.
# Wave Function Collapse Scripts:
In my tool/plugin there are three types of Wave Function Collapse. Simple WFC, Expand WFC and Continuous Tile WFC. I will explain them thoroughly below but please first read the [DS_BaseGen Documentation](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_BaseGen). That will help to understand about the scripts a bit better. Also every WFC script will have a threaded version as well and the script will have `_thread` post-fix to it. The threaded version scripts will run on a separate thread. Also it is recommended to use the threaded version as it will NOT freeze the application when large stages are made.

## 1. Simple Wave Function Collapse:

| ![Simple_WFC_Animation](https://imgur.com/ut4uUWh.gif) | ![Tiles](https://imgur.com/yMyUTXS.png) |
|:--:|:--:|
| *Fig 5a: Simple WFC - Animation* | *Fig 5b: Tile Sets* |

| ![Simple_WFC_Info_1.png](https://imgur.com/Nl9ykch.png) |
|:--:|
| *Fig 5c: Simple WFC - wfc_thread_city Scene Example.* |

This is the [ds_wfc_gen](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen) and the [ds_wfc_gen_thread](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_thread). The Simple WFC just makes the stage world once using the [rules](#2-tile-rules) that has been set. By once I mean the purpose of the generator is to create a stage in one process using the provided grid. This is the basic type of WFC. Let's look at the _Fig 5c_ to help understand how the Simple WFC generator works.

In _Fig 5a_ we are using the _wfc_thread_city_ scene example to help us understand the Simple WFC. If you run the scene you will see a city being made.
- **a.** _Simple WFC Script_ - This is the [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) that contains the [ds_wfc_gen](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen) or the [ds_wfc_gen_thread](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_thread) script. In this case it is the [ds_wfc_gen_thread](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_thread). This is the script that generates the stage world and in our case it is the 3D city world.
- **b.** _Grid_ - This is the grid that is used by the generator to create stages/world. In this case we are using [ds_grid_rect](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_grid_rect) as the grid for the generator. As of now you can ONLY set the _x_ and _y_ values of the grid which are length and width respectively. The _Grid_ object MUST be a child of the generator. The child does NOT need to be an immediate child but can be anywhere in the hierarchy and under the generator. Also click the [ds_grid_rect](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_grid_rect) link to better understand it in details.
- **c.** _[Data](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen#ds_wfc_data-_data)_ - This is the field where the [rules](#2-tile-rules) must be set and will use the data to create a grid data of the stage. Also click the _[Data](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen#ds_wfc_data-_data)_ link to better understand it in details.
- **d.** _[Is Lock Tiles](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen#bool-_is_lock_tiles--true)_ - This is the flag the determines if to lock the tiles once the WFC generator is done processing. In Simple WFC it does NOT matter if the tiles are locked or NOT because this script only processes the grid once. Also click the _[Is Lock Tiles](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen#bool-_is_lock_tiles--true)_ link to better understand it in details.
- **e.** _[Nuke Range](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen#int-_nuke_range--3)_ - The range of the nuke process. The higher the value the more tiles it will nuke. It is best to keep this value in the minimum range as making the value too high might reset the entire grid if a single failed tile is found. Also click the _[Nuke Range](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen#int-_nuke_range--3)_ link to better understand it in details.
- **f.** _[Nuke Limit](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen#int-_nuke_limit---1)_ - The number of nukes available to fire once a failed tile is found. This gives control to the user in how the generator should be processed. When maximum number of nukes have been fired then the generator will fail and stop the processing. Also click the _[Nuke Limit](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen#int-_nuke_limit---1)_ link to better understand it in details.
- **g.** _[Loop Limit](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen#int-_loop_limit---1)_ - The number of loops available for the generator. This gives control to the user in how the generator should be preccesed. When maximum number of loops have been reached then the generator will fail and stop processing. Also click the _[Loop Limit](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen#int-_loop_limit---1)_ link to better understand it in details.
- **h.** _[Debug Properties](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen#bool-_is_debug--false)_ - Properties for showing debug information while debugging or testing. Click the _[Debug Properties](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen#bool-_is_debug--false)_ link to better understand it in details.
- **i.** _[Is Start Setup](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_BaseGen#bool-_is_start_setup--true)_ - This flag checks if the generator should start the process during start up. If false then the generator needs to be called for starting the process. Click the _[Is Start Setup](https://github.com/deadlykam/Duniya_Skapare/wiki/DS_BaseGen#bool-_is_start_setup--true)_ link to better understand it in details.

## 2. Expand Wave Function Collapse:

| ![Expand_WFC_Animation](https://imgur.com/Nq0OSUA.gif) | ![Tiles](https://imgur.com/yMyUTXS.png) |
|:--:|:--:|
| *Fig 6a: Expand WFC - Animation* | *Fig 6b: Tile Sets* |

| ![Expand_WFC_Info_1.png](https://imgur.com/a9QRMYi.png) | 
|:--:| 
| *Fig 6c: Expand WFC - wfc_continuous_expand_city Scene Example.* |

This is the [ds_wfc_gen_expand](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_expand) and [ds_wfc_gen_expand_thread](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_expand_thread). The Expand WFC is a continuous WFC. The Expand WFC first generates the stage world using [Simple WFC](#1-simple-wave-function-collapse). After that it will expand the stage world using the current size of the grid. In _Fig 6a_ we are using the _wfc_continuous_expand_city_ scene example to show how the Expand WFC works.

Basically what Exapnd WFC does is it first generates the stage using the [Simple WFC](#1-simple-wave-function-collapse). Then you can choose which side you want to expand. For now you can expand in the North, East, South and West directions. If you look at _Fig 6a_ you will see that the Expand WFC is making the stage world grow in the selected direction. As the world gets bigger the processing time for generating new tiles for the stage world will increase as well. If you run the example _wfc_continuous_expand_city_ scene you can then use the Up, Right, Down and Left arrow keys to expand the grid in the North, East, South and West direction respectively.

This feature is still work in progress as sometimes the generator can NOT give a type to a tile meaning a tile can NOT be generated. This usually happens when the starting grid is too small or the [rules](https://github.com/deadlykam/Duniya_Skapare/wiki/Wave-Function-Collapse-Tool#2-tile-rules) are not set up properly.

Please see the explanation of _Fig 5c_ to understand _Fig 6c_. They have similar functionality.

## 3. Continuous Tile Wave Function Collapse:

| ![Continuous_Tile_WFC_Animation](https://imgur.com/4VHxug0.gif) | ![Tiles](https://imgur.com/oxMiJAU.png) |
|:--:|:--:|
| *Fig 7a: Continuous Tile WFC - Animation* | *Fig 7b: Tile Sets* |

| ![Continuous_Tile_WFC_Info_1.png](https://imgur.com/etRUKJy.png) | 
|:--:| 
| *Fig 7c: Continuous Tile WFC - wfc_continuous_tile_city Scene Example.* |

This is the [ds_wfc_gen_c_tile](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_c_tile) and [ds_wfc_gen_c_tile_thread](https://github.com/deadlykam/Duniya_Skapare/wiki/ds_wfc_gen_c_tile_thread). The Continuous Tile WFC is a continuous WFC. The Continuous Tile WFC first generates the stage world using [Simple WFC](#1-simple-wave-function-collapse). After that it creates 1 new tile for the stage in any empty direction. In _Fig 7a_ we are using _wfc_continuous_tile_city_ scene example to show how the Continuous Tile WFC works.

The Continuous Tile WFC first generates the world stage using the [Simple WFC](#1-simple-wave-function-collapse). Then you can choose from which tile you want to create a new tile. Basically you can create new tiles from the edge of the grid/stage. The generator will create one new tile and you can create/expand the grid/world as much as you want. If you look at _Fig 7a_ you will see how the Continuous Tile WFC is creating a new tile for the world.

This feature is still work in progress as sometimes the generator can NOT give a type to a tile. This usually happens when there aren't much transitions amongst the tiles in the [rules](https://github.com/deadlykam/Duniya_Skapare/wiki/Wave-Function-Collapse-Tool#2-tile-rules).

Please see the explanation of _Fig 5c_ to understand _a to i_ in _Fig7c_.
- **j.** _Ignore Height_ - This flag checks if a tile is allowed to be created beyond the limit of z-axis. If `true` then there will be NO limit in how high the tiles can be created. For now this feature will NOT work because height tile creation is still work in progress.

## Tutorials:
1. [Tutorial Duniya Skapare - Wave Function Collapse](https://github.com/deadlykam/Tutorial_Duniya_Skapare)