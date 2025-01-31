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
- virtual <ins>**OnAttachLayer**</ins>:
  - Arguments: <code style="color : teal">Texture2D</code> icon, <code style="color : teal">string</code> name


#### Methods
- virtual <ins>**OnAttachLayer**</ins>:
  - Arguments: <code style="color : teal">LBSLayer</code> layer
- virtual <ins>**DetachLayer**</ins>:
  - Arguments: <code style="color : teal">LBSModule</code> layer <code style="color : red">Unused</code>
- <ins>**GetRequiredModules**</ins>
- abstract <ins>**Clone**</ins>
- abstract <ins>**OnGUI**</ins>
---
### Inheritors 

- [<ins>AssitantMapElite</ins>](AssitantMapElite.md)
- [<ins>AssitantWFC</ins>](AssitantWFC.md)
- [<ins>GrammarAssistant</ins>](GrammarAssistant.md)
- [<ins>HillClimbingAssistant</ins>](HillClimbingAssistant.md)
