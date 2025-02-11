## Tile Connection Pairs

### ISILab.LBS.Modules

> ISILab.LBS.Modules.ConnectedTileMapModule
### Description 
A <ins>**Tile Connection Pair**</ins> is a Cloneable object with the purpose of storing [<ins>Tiles</ins>](Tiles.md) alongside any connections they have.

They work intrinsically with the [<ins>Connected Tile Map Module</ins>](Connected_TileMap_Modules.md) object.

### Tutorial
Connection Pairs are both created and manipulated by [<ins>Connected Tile Map Module</ins>](Connected_TileMap_Modules.md), and are modified through their variables and methods.

---
#### Properties
- <code style="color : teal">LBSTile</code> **Tile**: Stores a tile, which is read-only.

- <code style="color : teal">List\<string></code> **Connections**: Enumerates the tile's connections. Mostly an internal variable.

- <code style="color : teal">List<bool></code> **EditedByIA**: Stores which connections have been edited by the sidekick's AI and which haven't to prevent loops.

#### Constructors
One constructor exists for Tile Connection Pairs:
- It requires a tile, a list of connections and a list of "Edited by IA" bools to be submitted for it to properly work.

#### Methods
- <ins>**SetConnections**</ins>:
  - Arguments: <code style="color : teal">LBSTile</code> tile, <code style="color : teal">IEnumerable\<string></code> connections, <code style="color : teal">List\<bool></code> editedByIA
 
  Sets up all of *tile*'s connections by resetting both the connection list and whether it's been edited by an AI.
  
- <ins>**SetConnection**</ins>:
  - Arguments: <code style="color : teal">int</code> index, <code style="color : teal">string</code> connection, <code style="color : teal">bool</code> editedByIA

  Sets up a single connection of the tile. *editedByIA* is only checked true by the Hill Climbing Assistant.

- <ins>**Clone**</ins>:

  Returns a brand new Tile Connection Pair by creating a new object with the same variables.

- <ins>**Equals**</ins>:
  - Arguments: <code style="color : teal">object</code> obj

  Compares the Tile Connection Pair with another, by checking if their stored tiles, connections and bools are the same. It returns true unless any of these variables are found to be different.

- <ins>**GetHashCode**</ins>:

Unused. Must be in the code in order to rewrite <ins>Equals</ins>, but returns the object's individual hash code as an int.

---
### Related
-  [<ins>ConnectedTileMapModule</ins>](Connected_TileMap_Modules.md)