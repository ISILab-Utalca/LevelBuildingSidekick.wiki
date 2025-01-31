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
- <code style="color : teal">bool</code> **isRightClick**: indicates if the triggering comes from right click(i.e use the remover of an adder manipulator).
- <code style="color : teal">LBSManipulator</code> **adder**: reference to the adder from the remover manipulator.
- <code style="color : teal">LBSManipulator</code> **remover**: reference to the remover from the adder manipulator.
- <code style="color : teal">Vector2Int</code> **startPosition**: position of the OnMouseDown event.
- <code style="color : teal">Vector2Int</code> **currentPosition**: position of the OnMouseMove event.
- <code style="color : teal">Vector2Int</code> **endPosition**: position of the OnMouseUp event.
#### Methods
- <ins>**RegisterCallbacksOnTarget**</ins>:
- <ins>**UnregisterCallbacksFromTarget**</ins>:
- <ins>**UpdateFeedbackColor**</ins>:
- <ins>**SetFeedback**</ins>:
  - Arguments: <code style="color : teal">Feedback</code> feedback
- <ins>**StartFeedback**</ins>:
- <ins>**EndFeedback**</ins>:
- <ins>**OnInternalMouseDown**</ins>:
  - Arguments: <code style="color : teal">MouseDownEvent</code> e
- <ins>**OnInternalMouseMoven**</ins>:
  - Arguments: <code style="color : teal">MouseMoveEvent</code> e
- <ins>**OnInternalMouseUp**</ins>:
  - Arguments: <code style="color : teal">MouseUpEvent</code> e

- _abstract_ <ins>**Init**</ins>:
  - Arguments: <code style="color : teal">[<ins>LBSLayer</ins>](LBSLayer.md)</code> layer, <code style="color : teal">object</code> provider
- _virtual_ <ins>**OnMouseDown**</ins>:
  - Arguments: <code style="color : teal">VisualElement</code> target, <code style="color : teal">Vector2Int</code> startPosition, <code style="color : teal">MouseDownEvent</code> e
- _virtual_ <ins>**OnMouseMove**</ins>:
  - Arguments: <code style="color : teal">VisualElement</code> target, <code style="color : teal">Vector2Int</code> movePosition, <code style="color : teal">MouseMoveEvent</code> e
- _virtual_ <ins>**OnMouseUp**</ins>:
  - Arguments: <code style="color : teal">VisualElement</code> target, <code style="color : teal">Vector2Int</code> endPosition, <code style="color : teal">MouseUpEvent</code> e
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

