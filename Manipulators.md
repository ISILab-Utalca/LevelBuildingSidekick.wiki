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
#### Properties
    bool isRightClick: indicates if the triggering comes from right click(i.e use the remover of an adder manipulator).
    LBSManipulator adder: reference to the adder from the remover manipulator.
    LBSManipulator remover: reference to the remover from the adder manipulator.
    Vector2int startPosition: position of the OnMouseDown event.
    Vector2int currentPosition: position of the OnMouseMove event.
    Vector2Int endPosition: position of the OnMouseUp event.

#### Methods


---
### Inheritors 

ManipulateTesselation: Class related to displaying to the user a selected area.


General use:
* _Select_: Selects a layer from the layer panel.
* _ActOnRect_: Manipulator that draws a rectangle in an area, based on the mouse start and end position.

Interior Layer:

* _AddSchemaTile_: Adds a zone in an **interior layer**.
* _RemoveSchemaTile_: Removes a zone tile from an **interior layer**.
* 
* _SetZoneConnection_: Adds a connection between two zones in an **interior layer**.
* _RemoveAreaConnection_: Removes a zone connection in an **interior layer**.

* _SetSchemaTileConnection_: Sets a connection between two zones in an **interior layer**.
* _RemoveTileConnection_: Removes a zone connection from an **interior layer**.

Exterior layer:
* _AddEmptyTiles_: Adds an empty exterior tile in an **exterior layer** on the graph.
* _RemoveTileExterior_: Removes a tile from an **exterior layer**.

* _SetExteriorTileConnection_: Sets the connection of two tiles in the **exterior layer**.
* _RemoveConnection_: Removes an exterior connection in an **exterior layer**.


* _WaveFunctionCollapseManipulator_: Calls wave function collapse assistant to in an **exterior layer**.

Population Layer:
* _AddPopulationTile_: Adds a **population tile** to the graph.
* _RemovePopulationTile_: Removes a population tile in the **population layer**.

* _RotatePopulationTile_: Rotates a tile from a **population layer**.

Quest Layer:
* _CreateQuestNode_: Creates a quest node in a **quest layer**.
* _RemoveQuestNode_: Removes a quest node from a **quest layer**.

* _ConnectQuestNodes_: Connects two quest nodes in a **quest layer**.
* _RemoveQuestConnection_: Removes a quest connection between two quest nodes in the **quest layer**.












who dunnit!
* RemoveConnectionInArea: - no uses no clue what this thing does -
* RemoveTile: - exists for sure -
* SetQuestTargetArea: - exist, not used. why exist? -
* AddConnection: Adds a connection between two zones of an **interior layer** - NO IT DOES NOT!
