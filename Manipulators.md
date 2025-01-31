## LBSManipulator

### namespace

> ISILAB.LBS.Manipulators
### Description
abstract class used for user input(_manipulation of the working space_).

A manipulator may be an adder (painter) or remover. if the inheriting class
is either it must have a reference to each using **SetAddRemoveConnection()**, this way a single adder manipulator can:
- left click => add with manipulator.
- right click => to remove with manipulator.

it also stores click positions for different functionalities like drag, scroll, paint, remove, select or area select.

Besides the virtual functions of the class there are internal functionalities for each. 

### Tutorial
Create a child class. If the manipulator child will add or remove use the **SetAddRemoveConnection()** function.
Overwrite the functions:
- **OnMouseDown()**
- **OnMouseMove()**
- **OnMouseUp()**

---

---
#### Properties

- **IsVisible**: When true, allows the layer to be drawn on the LBS window.

- **IsBlocked** / **IsLocked**: <code style="color : red">Unused</code>.

- **Parent**: Points to the <ins>**Level Data**</ins> object that stores all layers.

- **ID**: The internal name of the layer.

- **Name**: The external name of the layer. It can be modified by the user through the <ins>**Layer Data**</ins> panel.

- **Modules**: Returns the list of [<ins>Modules</ins>](Modules.md) associated to the layer.

- **Behaviours**: Returns the list of [<ins>Behaviours</ins>](Behaviours.md) associated to the layer.

- **Assistants**: Returns the list of [<ins>Assistants</ins>](Assistants.md) associated to the layer.

- **GeneratorRules**: Returns the list of [<ins>Generator Rules</ins>](Generator_Rules.md) associated to the layer.

- **Settings** The [<ins>3D Generation Settings</ins>](3D_Generation_Settings.md) associated to the layer in order to be properly 3D generated.

- **TileSize**: The scale (in X and Y coordinates) in which the layer's [<ins>Tiles</ins>](Tiles.md) are represented and generated.

#### Methods


---
### Inheritors 

ManipulateTesselation: Class related to displaying to the user a selected area.


General use:
* _Select_: Selects a layer from the layer panel.
* _ActOnRect_: Manipulator that draws a rectangle in an area, based on the mouse start and end position.

Interior Layer:

* _AddSchemaTile_: Adds a zone in the graph.
* _RemoveSchemaTile_: Removes a zone tile from the graph.
* 
* _SetZoneConnection_: Adds a connection between two zones.
* _RemoveAreaConnection_: Removes a zone connection.

* _SetSchemaTileConnection_: Sets a connection between two zones.
* _RemoveTileConnection_: Removes a zone connection.

Exterior layer:
* _AddEmptyTiles_: Adds an empty exterior tile in the graph.
* _RemoveTileExterior_: Removes a tile from the graph.

* _SetExteriorTileConnection_: Sets the connection of two tiles in any of the cardinal directions.
* _RemoveConnection_: Removes an exterior connection between two tiles.


* _WaveFunctionCollapseManipulator_: Calls wave function collapse assistant to fill up empty tiles.

Population Layer:
* _AddPopulationTile_: Adds a tile to the graph.
* _RemovePopulationTile_: Removes a tile from the graph.

* _RotatePopulationTile_: Rotates a tile.

Quest Layer:
* _CreateQuestNode_: Creates a quest node in the graph.
* _RemoveQuestNode_: Removes a quest node from the graph.

* _ConnectQuestNodes_: Connects two quest nodes, directional connection.
* _RemoveQuestConnection_: Removes a quest connection between two quest nodes.

Incomplete:
* AddConnection: <code style="color : red">Unused</code>.
* RemoveConnectionInArea: <code style="color : red">Unused</code>.
* RemoveTile: <code style="color : red">Unused</code>.
* SetQuestTargetArea: <code style="color : red">Unused</code>.

