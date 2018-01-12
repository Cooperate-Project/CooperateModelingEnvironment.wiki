WORK IN PROGRESS


* Add the matching strategy `de.cooperateproject.modeling.textual.xtext.runtime.editor.CooperateEditorMatchingStrategy` to the editor
  * Otherwise, jumping between problems view and editor is not possible

### Creating Templates
It is possible to define custom templates in a templates.xml file, placed at the .ui project of the diagram type. Besides a name, an id and a short description, the context of the template and the pattern itself have to be provided. Autoinsert and enabled should be set true, deleted false.
Patterns are defined as follows:
* all elements of the pattern that should appear as plain text just like in the pattern, e.g. keywords: can be just typed. 
* elements which specifiy e.g. names: ${name} 
  * "name" will appear as a suggestion, but the user will be given the opportunity to change it.
* selections between elements of a specific type: $(variableName:CrossReference(ElementInMetamodel)}
  * the variableName can be used to use the same chosen value at all occurences of variables with the same name
  * the ElementInMetamodel specifies the element that should be placed here and so the type of elements the user can choose between. 
  * Example: 
    ```
    - port ${portName} realizes ${type:CrossReference(Port.realizedClassifier)}
    ```
    inserts a new, private port. "- port" and "realizes" will just appear as given in the template. "portName" allows      the user to either accept this name or change it without giving suggestions. For the type, there will appear all elements that are suitable for the realizedClassifier property of Port in the metamodel. 
* Complete Example: 
```
<template autoinsert="true" context="de.cooperateproject.modeling.textual.component.Component.Port" deleted="false" 
description="inserts a new port" enabled="true" id="cmpport" name="Insert port">
- port ${portName} realizes ${type:CrossReference(Port.realizedClassifier)}</template>
```