## Layers

### Namespace

> ISILAB.LBS.Components.LBSLayer
### Description 
Information for levels created through the Level Building Sidekick are handled primarily through a layer system. Layers help separate and categorize different aspects of the designed levels, providing the user with tools and a visual representation appropriate for all of its different types.

As of LBS' latest update, three types of layers are available to be created and manipulated: **Exterior Layers**, **Interior Layers**, **Population Layers** and **Quest Layers**.

### Tutorial
To add a layer to the project, simply click the **+** dropdown button on the <ins>**Layers**</ins> panel and select the type of layer to be added. This will create the layer and add it to the list of available layers to be manipulated.

By selecting any of the layers, the variety of tools for use will change depending on the chosen type. Additionally, several panels allow for modification of the layer:

-<ins>**3D Generator**</ins>: Allows the use of bundles to generate a 3D rendition of the created layer in the game space.

-<ins>**Layer Data**</ins>: Allows to modify the selected layer's data, including its name, icon and tile size.

-<ins>**Behaviors**</ins>: Allows to check and modify the layer's Behaviors.

-<ins>**AI Assistant**</ins>: Allows the use of AI for optimization of layers depending on context; for example, in interior layers, it'll specialize on the optimization of room connections.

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

#### Events
 - **OnTileSizeChange**: Mainly used to modify teselation size for tiles in graphical objects; This ensures the layer will be properly drawn.
 
 - **OnAddModule**: Triggers when a module is added through the <ins>**AddModule**</ins> method.

 - **OnReplaceModule**: Triggers when a module is replaced through the <ins>**ReplaceModule**</ins> method.

  - **OnRemoveModule**: Triggers when a module is removed through the <ins>**RemoveModule**</ins> method.

#### Methods


---
### Related
{{ List of other classes related to this}}