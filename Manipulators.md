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
- <code style="color : teal">[<ins>LBSManipulator</ins>](Manipulators.md)</code> **adder**: reference to the adder from the remover manipulator.
- <code style="color : teal">[<ins>LBSManipulator</ins>](Manipulators.md)</code> **remover**: reference to the remover from the adder manipulator.
- <code style="color : teal">Vector2Int</code> **startPosition**: position of the OnMouseDown event.
- <code style="color : teal">Vector2Int</code> **currentPosition**: position of the OnMouseMove event.
- <code style="color : teal">Vector2Int</code> **endPosition**: position of the OnMouseUp event.
#### Methods
- <ins>**RegisterCallbacksOnTarget**</ins>:
- <ins>**UnregisterCallbacksFromTarget**</ins>:
- <ins>**UpdateFeedbackColor**</ins>:
- <ins>**SetFeedback**</ins>:
  - Arguments: <code style="color : teal">[<ins>Feedback</ins>](Feedback.md)</code> feedback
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

[<ins>ManipulateTesselation</ins>](ManipulateTesselation.md): Class related to displaying to the user a selected area.


General use:
* [<ins>Select</ins>](Select.md): Selects a layer from the layer panel.
* [<ins>ActOnRect</ins>](ActOnRect.md): Manipulator that draws a rectangle in an area, based on the mouse start and end position.

Interior Layer:

* [<ins>AddSchemaTile</ins>](AddSchemaTile.md): Adds a zone in the graph.
* [<ins>RemoveSchemaTile</ins>](RemoveSchemaTile.md): Removes a zone tile from the graph.
* 
* [<ins>SetZoneConnection</ins>](SetZoneConnection.md): Adds a connection between two zones.
* [<ins>RemoveAreaConnection</ins>](RemoveAreaConnection.md): Removes a zone connection.

* [<ins>SetSchemaTileConnection</ins>](SetSchemaTileConnection.md): Sets a connection between two zones.
* [<ins>RemoveTileConnection</ins>](RemoveTileConnection.md): Removes a zone connection.

Exterior layer:
* [<ins>AddEmptyTiles</ins>](AddEmptyTiles.md): Adds an empty exterior tile in the graph.
* [<ins>RemoveTileExterior</ins>](RemoveTileExterior.md): Removes a tile from the graph.

* [<ins>SetExteriorTileConnection</ins>](SetExteriorTileConnection.md): Sets the connection of two tiles in any of the cardinal directions.
* [<ins>RemoveConnection</ins>](RemoveConnection.md): Removes an exterior connection between two tiles.


* [<ins>WaveFunctionCollapseManipulator</ins>](WaveFunctionCollapseManipulator.md): Calls wave function collapse assistant to fill up empty tiles.

Population Layer:
* [<ins>AddPopulationTile</ins>](AddPopulationTile.md): Adds a tile to the graph.
* [<ins>RemovePopulationTile</ins>](RemovePopulationTile.md): Removes a tile from the graph.

* [<ins>RotatePopulationTile</ins>](RotatePopulationTile.md): Rotates a tile.

Quest Layer:
* [<ins>CreateQuestNode</ins>](CreateQuestNode.md): Creates a quest node in the graph.
* [<ins>RemoveQuestNode</ins>](RemoveQuestNode.md): Removes a quest node from the graph.

* [<ins>ConnectQuestNodes</ins>](ConnectQuestNodes.md): Connects two quest nodes, directional connection.
* [<ins>RemoveQuestConnection</ins>](RemoveQuestConnection.md): Removes a quest connection between two quest nodes.

Incomplete:
* [<ins>AddConnection</ins>](AddConnection.md): <code style="color : red">Unused</code>.
* [<ins>RemoveConnectionInArea</ins>](RemoveConnectionInArea.md): <code style="color : red">Unused</code>.
* [<ins>RemoveTile</ins>](RemoveTile.md): <code style="color : red">Unused</code>.
* [<ins>SetQuestTargetArea</ins>](SetQuestTargetArea.md): <code style="color : red">Unused</code>.

