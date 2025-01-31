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

- <code style="color : teal">bool</code> **IsVisible**: When true, allows the layer to be drawn on the LBS window.

- <code style="color : teal">bool</code> **IsBlocked** / **IsLocked**: <code style="color : red">Unused</code>.

- <code style="color : teal">LBSLevelData</code> **Parent**: Points to the <ins>**Level Data**</ins> object that stores all layers.

- <code style="color : teal">string</code> **ID**: The internal name of the layer.

- <code style="color : teal">string</code> **Name**: The external name of the layer. It can be modified by the user through the <ins>**Layer Data**</ins> panel.

- <code style="color : teal">List<LBSModule\></code> **Modules**: Returns the list of [<ins>Modules</ins>](Modules.md) associated to the layer.

- <code style="color : teal">List<LBSBehaviour\></code> **Behaviours**: Returns the list of [<ins>Behaviours</ins>](Behaviours.md) associated to the layer.

- <code style="color : teal">List<LBSAssistant\></code> **Assistants**: Returns the list of [<ins>Assistants</ins>](Assistants.md) associated to the layer.

- <code style="color : teal">List<LBSGeneratorRule\></code> **GeneratorRules**: Returns the list of [<ins>Generator Rules</ins>](Generator_Rules.md) associated to the layer.

- <code style="color : teal">Generator3D.Settings</code> **Settings** The [<ins>3D Generation Settings</ins>](3D_Generation_Settings.md) associated to the layer in order to be properly 3D generated.

- <code style="color : teal">Vector2Int</code> **TileSize**: The scale (in X and Y coordinates) in which the layer's [<ins>Tiles</ins>](Tiles.md) are represented and generated.

#### Events
 - **OnTileSizeChange**: Mainly used to modify teselation size for tiles in graphical objects; This ensures the layer will be properly drawn.
 
 - **OnAddModule**: Triggers when a module is added through the <ins>**AddModule**</ins> method.

 - **OnReplaceModule**: Triggers when a module is replaced through the <ins>**ReplaceModule**</ins> method.

  - **OnRemoveModule**: Triggers when a module is removed through the <ins>**RemoveModule**</ins> method.

#### Constructors

Two different constructors exist for the creation of layer objects:
- The first one requires no arguments. It initializes all variables as defaults and creates a new Module list.
- The second one requires initialization of all variables on the layer manually. This constructor is reserved for the usage of the <ins>**Clone()**</ins> method.

#### Methods

- <ins>**ReplaceModule**</ins>:
  - Arguments: <code style="color : teal">LBSModule</code> oldModule, <code style="color : teal">LBSModule</code> newModule

  Removes oldModule from the layer's module list, then inserts newModule in its place, effectively replacing the former.

- <ins>**Reload**</ins>:  
Executes the <ins>OnAttach</ins> methods in all modules, assistants and behaviours in the layer. The method is mainly used to update the objects' owners.

- <ins>**AddBehaviour**</ins>:
  - Arguments: <code style="color : teal">LBSBehaviour</code> behaviour 
  
  Checks if <ins>behaviour</ins> exists within the layer's behaviour list. If not, it is added to the layer alongside any modules necessary to its proper functioning.

- <ins>**RemoveBehaviour**</ins>:
  - Arguments: <code style="color : teal">LBSBehaviour</code> behaviour 

  Removes <ins>behaviour</ins> from the layer's behaviour list.

- <ins>**AddGeneratorRule**</ins>:
  - Arguments: <code style="color : teal">LBSGeneratorRule</code> rule

  Adds <ins>rule</ins> to the layer's generator rule list.

- <ins>**RemoveGeneratorRule**</ins>:
  - Arguments: <code style="color : teal">LBSGeneratorRule</code> rule

    Removes <ins>rule</ins> from the layer's generator rule list.

- <ins>**AddAssistant**</ins>:
  - Arguments: <code style="color : teal">LBSAssistant</code> assistant

  Checks if <ins>assistant</ins> exists within the layer's assistant list. If not, it is added to the layer alongside any modules necessary to its proper functioning.

- <ins>**RemoveAssistant**</ins>:
  - Arguments: <code style="color : teal">LBSAssistant</code> assistant

  Removes <ins>assistant</ins> from the layer's assistant list.

- <ins>**AddModule**</ins>:
  - Arguments: <code style="color : teal">LBSModule</code> module

  Checks if <ins>module</ins> exists within the layer's module list. If not, it is added to the layer and updated.

- <ins>**RemoveModule**</ins>:
  - Arguments: <code style="color : teal">LBSModule</code> module

  Removes <ins>module</ins> from the layer's module list, then executes all methods relevant to its deletion.

- <ins>**GetModule**</ins>:
  - Arguments: <code style="color : teal">int</code> index // <code style="color : teal">string</code> ID // T : <code style="color : teal">LBSAssistant</code> , <code style="color : teal">string</code> ID

  Returns a module depending on its search parameters. Searching it by index will return it depending on its place in the layer's module list, and searching it by ID will return the first module with a matching ID. 

  Lastly, by providing it with a T parameter, modules can be searched based on their specific subtypes (ex. ConnectedZonesModule). If provided with a T parameter, it can be searched without an ID parameter; it'll simply return the first module it finds.

- <ins>**GetAssistant**</ins>:
  - Arguments: <code style="color : teal">string</code> ID, T : <code style="color : teal">LBSAssistant</code> 

  Returns an assistant based on its ID. It can also be searched, through the T parameter, based on the assistant's subclass. (ex. HillClimbingAssistant)

- <ins>**GetBehaviour**</ins>:
  - Arguments: <code style="color : teal">string</code> ID, T : <code style="color : teal">LBSBehaviour</code> 

    Returns a behaviour based on its ID. It can also be searched, through the T parameter, based on the behaviour's subclass. (ex. PopulationBehavior)

- <ins>**SetModule**</ins>:
  - Arguments: T : <code style="color : teal">LBSModule</code> module, <code style="color : teal">string</code> key

  Sets <ins>module</ins> in place of a module that shares its subclass, effectively updating its variables.

- <ins>**ToFixedPosition**</ins>:
  - Arguments: <code style="color : teal">Vector2</code> position //  <code style="color : teal">Vector2</code> startPos, <code style="color : teal">Vector2</code> endPos

  Addapts the coordinates of a vector (or a line) through the layer's tile size, more accurately placing them in the level's space.

- <ins>**Clone**</ins>:

Clones the layer with all included objects and returns it. This includes modules, assistants, behaviours and generator rules.

- <ins>**Equals**</ins>:
  - Arguments: <code style="color : teal">object</code> obj

<ins>obj</ins> is compared to the current layer. They will be considered truly equal if they have the same module, assistant, behavior and generator rule lists.

- <ins>**GetHashCode**</ins>:

Unused. Must be in the code in order to rewrite <ins>Equals</ins>, but returns the object's individual hash code as an int.

- <ins>**ToString**</ins>:

Turns a provided object into a string.

---
### Related
- [<ins>LBSModule</ins>](Modules.md)
- [<ins>LBSBehaviour</ins>](Behaviours.md)
- [<ins>LBSAssistant</ins>](Behaviours.md)
- [<ins>LBSGeneratorRule</ins>](Behaviours.md)