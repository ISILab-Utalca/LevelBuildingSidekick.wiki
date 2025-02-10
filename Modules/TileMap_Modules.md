## Tile Map Modules

### ISILab.LBS.Modules

> ISILab.LBS.Modules.TileMapModule
### Description 
A Tile Map Module is an inherited class of [<ins>Module</ins>](Modules.md) that can be added to a [<ins>Layer</ins>](Layers.md) object, giving it the capability to store [<ins>Tiles</ins>](Tiles.md) and information within them.

### Tutorial
A <ins>**Tile Map Module**</ins> can be added to a <ins>**Layer**</ins> object through the latter's <ins>**AddModule**</ins> method. For this, the module must be initialized beforehand through one of its constructors and added afterwards.

To access it, the method <ins>**GetModule**</ins> can be overloaded with the type of module to be obtained in order to access it. For a Tile Map Module, it must be formatted in this way:

> Layer.GetModule\<TileMapModule>(ID)

---
#### Properties
- <code style="color : teal">Vector2</code> **CellSize**: Returns the Layer object's TileSize.

- <code style="color : teal">Vector2</code> **Origin**: Gets or sets the origin position of the rectangle representing the layer's tile collective, or the bounds rectangle.

- <code style="color : teal">Vector2</code> **Centroid**: Gets or sets the center position of the bounds rectangle.

- <code style="color : teal">Vector2</code> **Size**: Obtains the size of the bounds rectangle.

- <code style="color : teal">int</code> **Width**: Returns the x portion of the Size property.

- <code style="color : teal">int</code> **Height**: Returns the y portion of the Size property.

- <code style="color : teal">int</code> **TileCount**: The amount of tiles present in the module.

- <code style="color : teal">List\<LBSTile></code> **Tiles**: Returns the list of [<ins>Tiles</ins>](Tiles.md) in the module.

#### Events
 - **OnAddTile**.
 - **OnRemoveTile**.

#### Methods
- <ins>**AddTile**</ins>:
  - Arguments: <code style="color : teal">LBSTile</code> tile

  Adds *tile* to the layer, updating the internal dictionary and removing any previous tiles in the position.

- <ins>**AddTiles**</ins>:
  - Arguments: <code style="color : teal">List\<LBSTile></code> tiles

  Adds every tile object in *tiles* to the layer.

- <ins>**GetTile**</ins>:
  - Arguments: <code style="color : teal">Vector2Int</code> pos

  Obtains the tile in the position represented by *pos*.

- <ins>**GetTileAt**</ins>:
  - Arguments: <code style="color : teal">int</code> index

  Returns the tile corresponding to the index in the module's tile list.

- <ins>**RemoveTile**</ins>:
  - Arguments: <code style="color : teal">LBSTile</code> tile

  Removes a tile from the list and removes all residual data referencing it from the module. 

- <ins>**RemoveAt**</ins>:
  - Arguments: <code style="color : teal">int</code> index / Arguments: <code style="color : teal">Vector2Int</code> position

  Removes a tile based on either its index on the module's tile list or its position, then removes residue.

- <ins>**RemoveTiles**</ins>:
  - Arguments: <code style="color : teal">List\<LBSTile></code> tiles

  Removes every tile in the provided list from the module's tile list.

- <ins>**IsEmpty**</ins>:

  Returns true if the module has no tiles on its tile list.

- <ins>**GetBounds**</ins>:

  Returns a rectangle with coordinates created from the location of every tile in the layer, with its x, y, width and height positions formed from the positions of the tiles with furthest corresponding positions.

  The method will return a default rectangle if there are no tiles to get information from.

- <ins>**GetTileNeighbor**</ins>:
  - Arguments: <code style="color : teal">LBSTile</code> tile, <code style="color : teal">Vector2Int</code> direction

  Returns the tile corresponding to the sum between *tile*'s position and the *direction* provided.

- <ins>**GetTileNeighbors**</ins>:
  - Arguments: <code style="color : teal">LBSTile</code> tile, <code style="color : teal">List\<Vector2Int></code> directions

  Returns a list of all the tiles that correspond to the sum between *tile*'s position and every direction provided.

- <ins>**Contains**</ins>:
  - Arguments: <code style="color : teal">Vector2Int</code> pos

  Returns true if a tile exist in the position provided in *pos*.

- <ins>**Clear**</ins>:

  Removes every tile from the module.

- <ins>**Rewrite**</ins>:
  - Arguments: <code style="color : teal">LBSModule</code> other

  Replaces this module's properties with *other*'s, then reloads the tiles inside of it by clearing the module and readding all tiles.

- <ins>**Clone**</ins>:

  Creates and returns a clone of this module for storage.

- <ins>**Print**</ins>:

  Prints the module's information and properties via debug logs.

- <ins>**GetSelected**</ins>:
  - Arguments: <code style="color : teal">Vector2Int</code> position

  Returns a tile according to the *position* value, or an empty list if there is no tile on it.

- <ins>**Equals**</ins>:
  - Arguments: <code style="color : teal">object</code> obj

  Compares the module to another Tile Map Module, checking if all of their properties properly equal each other, including its tile count and the content within each tile in its tile list.

  - <ins>**GetHashCode**</ins>:

Unused. Must be in the code in order to rewrite <ins>Equals</ins>, but returns the object's individual hash code as an int.

---
### Related
-  [<ins>**LBSModule**</ins>](Modules.md): Parent class.
-  [<ins>ConnectedTileMapModule</ins>](Connected_TileMap_Modules.md)
-  [<ins>SectorizedTileMapModule</ins>](Sectorized_TileMap_Modules.md)
-  [<ins>ConnectedZonesModule</ins>](Connected_Zones_Modules.md)
-  [<ins>ConstrainsZonesModule</ins>](Constraints_Zones_Modules.md)
