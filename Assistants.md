## LBSAssistant

### namespace

> ISILAB.LBS.Assitants
### Description
abstract class used for assistance classes that support the creation of content for the different types of layers (interior/exterior/population/quest). Each of the inheritor classes uses different algorithms suitable for their respective content.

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
 - <code style="color : teal">LBSLayer</code> Owner: it's the layer that owns(uses) the assistant. 
 - <code style="color : teal">Texture2D</code> Icon: icon that represents the assistant, meant to be displayed in the UI. 
 - <code style="color : teal">string</code> Name: name of the assistant. 
#### Methods


---
### Inheritors 

[<ins>AssitantMapElite</ins>](AssitantMapElite.md)
[<ins>AssitantWFC</ins>](AssitantWFC.md)
[<ins>GrammarAssistant</ins>](GrammarAssistant.md)
[<ins>HillClimbingAssistant</ins>](HillClimbingAssistant.md)
