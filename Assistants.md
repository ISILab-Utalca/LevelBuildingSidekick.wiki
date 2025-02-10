## LBSAssistant

### namespace

> ISILAB.LBS.Assitants
### Description
abstract class used for assistance classes that support the creation of content for the different types of layers (interior/exterior/population/quest). Each of the inheritor classes uses different algorithms suitable for their respective content.

### Tutorial
Create a child class, make sure it's functionalities suit the layer it'll be used on. Overwrite OnGUI function if needed for unique display functionalities on the Assistant panel.

---
#### Properties
 - <code style="color : teal">LBSLayer</code> **Owner**: points to the layer that uses the assistant. 
 - <code style="color : teal">Texture2D</code> **Icon**: icon to display the assistant. 
 - <code style="color : teal">string</code> **Name**: name of the assistant. 

#### Events
- **OnStart**: called at the start of the content generation process.
- **OnTermination**: called at the end of the content generation process.

#### Constructor
- <ins>**LBSAssistant**</ins>:
  - Arguments: <code style="color : teal">Texture2D</code> icon, <code style="color : teal">string</code> name


#### Methods
- _virtual_ <ins>**OnAttachLayer**</ins>: Assigns the parameter as the owner.
  - Arguments: <code style="color : teal">LBSLayer</code> layer
- _virtual_ <ins>**DetachLayer**</ins>: Sets the owner property to null.
  - Arguments: <code style="color : teal">LBSModule</code> layer <code style="color : red">Unused</code>
- <ins>**GetRequiredModules**</ins> Gets all the [<ins>RequiredModuleAttributes</ins>](RequiredModuleAttributes.md) types for assistant's proper functionality.
- _abstract_ <ins>**Clone**</ins>: Meant to get a clone of the assistant.
- _abstract_ <ins>**OnGUI**</ins>: Called whenever the visual element meant to display the assistant's properties or functionalities must be updated.
---
### Inheritors 

- [<ins>AssistantMapElite</ins>](AssistantMapElite.md)
- [<ins>AssistantWFC</ins>](AssistantWFC.md)
- [<ins>GrammarAssistant</ins>](GrammarAssistant.md)
- [<ins>HillClimbingAssistant</ins>](HillClimbingAssistant.md)
