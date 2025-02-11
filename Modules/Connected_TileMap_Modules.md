## Connected Tile Map Modules

### ISILab.LBS.Modules

> ISILab.LBS.Modules.ConnectedTileMapModule
### Description 
A <ins>**Connected Tile Map**</ins> is an inherited class of [<ins>Module</ins>](Modules.md) that can be added to a [<ins>Layer</ins>](Layers.md) object; when added, it allows it to set up connections between its [<ins>Tiles</ins>](Tiles.md) through <ins>**Connection Pairs**</ins>.

[<ins>Connection Pairs</ins>](Tile_Connection_Pairs.md) are an additional object class stored in the same script, which allows tiles to be saved alongside their connections.

### Tutorial
A <ins>**Connected Tile Map Module**</ins> can be added to a <ins>**Layer**</ins> object through the latter's <ins>**AddModule**</ins> method. For this, the module must be initialized beforehand through one of its constructors and added afterwards.

To access it, the method <ins>**GetModule**</ins> can be overloaded with the type of module to be obtained in order to access it. For a Connected Tile Map Module, it must be formatted in this way:

> Layer.GetModule\<ConnectedTileMapModule>(ID)

---
#### Properties

- <code style="color : teal">int</code> **ConnectedDirections**: Represents all the possible connections a tile can have. Defaults at 4, but can be set to different values.

#### Events
- <ins>OnAddPair</ins>: Invoked when a new ConnectedTilePair is created.
- <ins>OnAddPair</ins>: Invoked when a ConnectedTilePair is removed.

#### Constructors
Two different constructors exist for the creation of Connected Tile Map Modules, which take base Module constructors as a base:
- The first one creates an empty Connected Tile Map Module with no properties and a default ID name.
- The second one can be loaded with a list of tiles, the number of directions and an ID, and will immediately add the referenced connections to every tile.

#### Methods
- <ins>**SetConnection**</ins>:
  - Arguments: <code style="color : teal">LBSTile</code> tile, <code style="color : teal">int</code> direction, <code style="color : teal">string</code> connection, <code style="color : teal">bool</code> editedByIA

  Sets a particular connection from *tile* based on the [<ins>connection pair</ins>](Tile_Connection_Pairs.md)'s internal method.

- <ins>**SetConnections**</ins>:
  - Arguments: <code style="color : teal">LBSTile</code> tile, <code style="color : teal">List\<string></code> connections, <code style="color : teal">List\<bool></code> canBeEditedByIA

  Sets *tile*'s connections based on the [<ins>connection pair</ins>](Tile_Connection_Pairs.md)'s internal method.

- <ins>**AddPair**</ins>:
  - Arguments: <code style="color : teal">LBSTile</code> tile, <code style="color : teal">List\<string></code> connections, <code style="color : teal">List\<bool></code> canBeEditedByIA

  Creates a new Connection Pair object with the provided information, then adds it to the connection pair list if the tile inside of it is valid.

- <ins>**GetPair**</ins>:
  - Arguments: <code style="color : teal">LBSTile</code> tile

  Returns the respective connection pair if *tile* has a one associated with it.

  - <ins>**GetConnections**</ins>:
  - Arguments: <code style="color : teal">LBSTile</code> tile

  Returns *tile*'s connection list.

  - <ins>**RemoveTile**</ins>:
  - Arguments: <code style="color : teal">LBSTile</code> tile / <code style="color : teal">int</code> index

  Removes a connection pair from the list, if the tile for it exists. It can also remove a pair according to its index in the connection pair list.
  It also invokes all relevant "on remove" events.

- <ins>**GetBounds**</ins>:

  Returns a rectangle with coordinates created from the location of this module's connection pairs. If no pairs exist, it'll return a default rectangle instead.

- <ins>**IsEmpty**</ins>:

  Returns true if the module has no connection pairs.

- <ins>**Clear**</ins>:

  Removes every connection pair from the module.

- <ins>**Clone**</ins>:

  Creates and returns a clone of this module for storage.

- <ins>**Rewrite**</ins>:
  - Arguments: <code style="color : teal">LBSModule</code> module

  Rewrites this object's variables with *module*'s own values, if *module* is found to be a Connected Tile Map module.

- <ins>**Print**</ins>:

  Prints the module's information and properties via debug logs.

- <ins>**Equals**</ins>:
  - Arguments: <code style="color : teal">object</code> obj

  Compares the module to another Connected Tile Map Module, comparing their direction variable and every connection pair stored within them. Returns true if found equal, false if otherwise.

  - <ins>**GetHashCode**</ins>:

Unused. Must be in the code in order to rewrite <ins>Equals</ins>, but returns the object's individual hash code as an int.

---
### Related
-  [<ins>**LBSModule**</ins>](Modules.md): Parent class.
-  [<ins>TileMapModule</ins>](TileMap_Modules.md)
-  [<ins>SectorizedTileMapModule</ins>](Sectorized_TileMap_Modules.md)
-  [<ins>ConnectedZonesModule</ins>](Connected_Zones_Modules.md)
-  [<ins>ConstrainsZonesModule</ins>](Constraints_Zones_Modules.md)