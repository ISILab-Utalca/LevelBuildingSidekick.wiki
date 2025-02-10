## AssistantWFC

### Namespace

> ISILAB.LBS.Assistant
### Description 
The assistant makes use of the _Wave Function Collapse_ algorithm to generate content in the graph. Particularely for tiles in an exterior layer. The algorithm is called from the [<ins>WaveFunctionCollapseManipulator</ins>](WaveFunctionCollapseManipulator.md).

### Tutorial
1. In the LBS main window, create a new "Exterior Layer".
2. Select the exterior layer.
3. Create empty tiles in the graph.
4. in the toolbox select Wave Function Collapse button.
<img width="45" alt="image" src="https://github.com/user-attachments/assets/5cfadb3e-04ba-4e68-994d-338d3cba2eca" />
5. Select an area of tiles within the graph.

---
#### Properties
- <code style="color : teal">bool</code> **overrideValues** : <code style="color : indicates if the previous connection on a given position should be cleared.

- <code style="color : teal">[<ins>Bundle</ins>](Bundle.md)</code> **targetBundleRef**: reference to the bundle that contains all the content that's used in the WFC algorithm. i.e it contains all the possible states a tile may have and it's conditions to be collapsed.

- <code style="color : teal">string</code> **bundlePath**: reference to the bundle asset path within the project's folder, it is obtained using GUID.

- <code style="color : teal">string</code> **defaultBundleGuid**: reference to the default bundle in case the GUID or the bundlePath are not found.

- <code style="color : teal">List<Vector2Int></code> **Positions**: references the positions of tiles that were within the graph area selection of the user. 

- <code style="color : teal">List<Vector2int\></code> **Directions**: gets the edges of a position, from the Static Class [<ins>Directions.Bidimensional</ins>](Directions.Bidimensional.md).

#### Events
 - **OnTileSizeChange**: Mainly used to modify teselation size for tiles in graphical objects; This ensures the layer will be properly drawn.
 
 - **OnAddModule**: Triggers when a module is added through the <ins>**AddModule**</ins> method.

 - **OnReplaceModule**: Triggers when a module is replaced through the <ins>**ReplaceModule**</ins> method.

  - **OnRemoveModule**: Triggers when a module is removed through the <ins>**RemoveModule**</ins> method.

#### Constructors

its constructor calls the OnGUI().

#### Methods

- override <ins>**OnGui**</ins>: sets the targetBundleRef, if it does not exist, then loads the defaultBundleGuid, else it sets the bundlePath, to the targetBundleRef and sets the defaultBundleGuid to the one corresponding to the reference. 

- <ins>**Execute**</ins>:  
Executes the algorithm (WFC), to collapse all the tiles in the Positions list, it sets the tile value according to the instance's targetBundleRef.

- <ins>**GetTileToCalc**</ins>:
  - Arguments: <code style="color : teal">List<Vector2Int></code> **positions**, 
<code style="color : teal">TileMapModule</code> **map**, 
<code style="color : teal">ConnectedTileMapModule</code> *connected**

  Returns a list of LBSTiles, corresponding to the positions under the graph area selected by the user.

- <ins>**CalcCandidates**</ins>:
  - Arguments: <code style="color : teal">LBSTile</code> tile, 
<code style="color : teal">LBSDirectionedGroup</code> group, 

  Returns a list of Candidates that are valid for a tile's complete collapse.

- <ins>**SetConnectionNei(Neighbors)**</ins>:
  - Arguments: <code style="color : teal">LBSTile</code> origin,
<code style="color : teal">LBSTile[]</code> neis(neighbors),
<code style="color : teal">List<LBSTile></code> closed,

      Sets the connections of the origin tile, based on the neighbours and the non-closed tiles.

- <ins>**Compare**</ins>:
  - Arguments: <code style="color : teal">string[]</code> a,
<code style="color : teal">string[]</code> b

  Returns wether both strings are the same or not.

- <ins>**GetBundle**</ins>:
  - Arguments: <code style="color : teal">string</code> bundleID

  Returns a bundle from the LBSAssetStorage instance, by checking all of the existing bundles until, the one with the argument is found.

- <ins>**Equals**</ins>:
  - Arguments: <code style="color : teal">object</code> obj

  Returns wether the current instance is the same as the argument instance.
