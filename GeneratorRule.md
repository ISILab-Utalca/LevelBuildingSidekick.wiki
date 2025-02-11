## LBSGeneratorRule

### namespace

> ISILAB.LBS.Generators
### Description
Abstract class meant to guarantee that conditions are met in order to generate content in a scene, from an LBSlayer data.

---
 #### Properties
 - <code style="color : teal">[<ins>Generator3D</ins>](Generator3D.md)</code>: reference to a generation class.

#### Methods
- _abstract_ <ins>**Generate**</ins>: Generates the game object with all the content of a layer, applying generator settings.
  - Arguments: <code style="color : teal">LBSLayer</code> layer, 
<code style="color : teal">Generator3D.Settings</code> settings 

- _abstract_ <ins>**CheckViability**</ins>: Checks if the layer is viable for content generation.
  - Arguments: <code style="color : teal">LBSLayer</code> layer, 

- _abstract_ <ins>**Clone**</ins>: Clone this object to obtain a new instance of it.


---
### Inheritors 
- [<ins>SchemaRuleGenerator</ins>](SchemaRuleGenerator.md)
- [<ins>SchemaRuleGeneratorExterior</ins>](SchemaRuleGeneratorExterior.md)
- [<ins>QuestRuleGenerator</ins>](QuestRuleGenerator.md)
- [<ins>PopulationRuleGenerator</ins>](PopulationRuleGenerator.md)
- [<ins>ExteriorRuleGenerator</ins>](ExteriorRuleGenerator.md)
