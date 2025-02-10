## Modules

### Namespace

> ISILab.LBS.Modules

### Description 

A [<ins>Layer</ins>](Layers.md) object may be connected to one or multiple modules through its <ins>Modules</ins> list. These modules are allowed to provide their respective layers with various functionalities and additional methods.

The Module class is divided in multiple subcategories based on inherited classes. The following are all subclasses of the LBSModule object:

-  [<ins>TileMapModule</ins>](TileMap_Modules.md)
-  [<ins>ConnectedTileMapModule</ins>](Connected_TileMap_Modules.md)
-  [<ins>SectorizedTileMapModule</ins>](Sectorized_TileMap_Modules.md)
-  [<ins>ConnectedZonesModule</ins>](Connected_Zones_Modules.md)
-  [<ins>ConstrainsZonesModule</ins>](Constraints_Zones_Modules.md)


### Tutorial
A <ins>**Module**</ins> can be added to a <ins>**Layer**</ins> object through the latter's method, <ins>**AddModule**</ins>. A new module can also be replaced via <ins>**ReplaceModule**</ins> or updated via <ins>**SetModule**</ins>.

A Module and its values can also be accessed and modified directly through the <ins>**GetModule**</ins> method based on its index in the <ins>**Modules**</ins> list or its ID within the Layer, or by simply accessing the <ins>**Modules**</ins> value in itself.

#### Properties
- <code style="color : teal">LBSLayer</code> **Owner**: The Layer object that owns this module. It is updated whenever a Module is modified.

- <code style="color : teal">string</code> **ID**: The internal name of this module.

---

#### Events
 - **OnChanged**: Used to update the module whenever it has to be modified. Mainly used to update critical information, like the module's owner.

#### Constructors
Two different constructors exist for the creation of Module objects:
- The first requires no arguments. It simply creates a new module with a default ID named after the module type.
- The second allows for initialization of the ID manually through a string object.

### Methods
#### Virtual Methods
- <ins>**OnAttach**</ins>:
  - Arguments: <code style="color : teal">LBSLayer</code> layer

  Updates the owner of this module with the Layer object that currently owns it.

- <ins>**OnDetach**</ins>:
  - Arguments: <code style="color : teal">LBSLayer</code> layer

  Makes the owner of this module null.

- <ins>**Reload**</ins>:
  - Arguments: <code style="color : teal">LBSLayer</code> layer
 
  Updates the owner of this module with the Layer object that currently owns it.

- <ins>**Print**</ins>:
 
  Prints all values of the module in a debug log.

- <ins>**GetBounds**</ins>:
 
  Unimplemented as a virtual layer. Returns a default rectangle.

- <ins>**Rewrite**</ins>:
  - Arguments: <code style="color : teal">LBSModule</code> other
 
  Unimplemented as a virtual layer.

#### Abstract Methods
- <ins>**Clear**</ins>

- <ins>**IsEmpty**</ins>

- <ins>**Clone**</ins>

#### Inherited Classes

The following classes inherit all methods from LBSModule and represent the different modules that can be added to LBSLayer.
-  [<ins>TileMapModule</ins>](TileMap_Modules.md)
-  [<ins>ConnectedTileMapModule</ins>](Connected_TileMap_Modules.md)
-  [<ins>SectorizedTileMapModule</ins>](Sectorized_TileMap_Modules.md)
-  [<ins>ConnectedZonesModule</ins>](Connected_Zones_Modules.md)
-  [<ins>ConstrainsZonesModule</ins>](Constraints_Zones_Modules.md)
---
### Related
- [<ins>LBSLayer</ins>](Layers.md)
- [<ins>LBSBehaviour</ins>](Behaviours.md)
- [<ins>LBSAssistant</ins>](Assistants.md)
- [<ins>LBSGeneratorRule</ins>](Generator_Rules.md) 

