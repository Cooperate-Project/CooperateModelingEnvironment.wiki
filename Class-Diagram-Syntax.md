## General elements
* A class diagram always starts with `@start-cls`, ends with `@end-cls`, and requires to put a title in quotation marks right after the start tag, e.g. `@start-cls “My Title”`. In the second place, the default package “RootElement” must be declared with `rootPackage RootElement`. So the basic structure of a class diagram look like the following example:
```
   @start-cls „My Title“
   rootPackage RootElement
   @end-cls
```  
* Unique identifier are used to define core UML elements, for instance, classes, associations, packages, interfaces, etc.
* Indentation are not relevant – everything can be formatted left-aligned. Though, spaces are relevant to distinguish between elements. Strings are not restricted in length and must be put in quotation marks. 
* The actual description of an element, e.g. a class desciption, is included in braces and starts right after the element identifier. It is recommended to put the opening brace on the same line as the element identifier. The closing brace shall be put on a single line to facilitate finding enclosed element blocks:     
```
    class Classname{
    }
```
* The order of elements within a class diagram is pre-defined and must be kept. At first, the imports are defined followed by classifiers, associations, and packages. Details of each element desciption is given in the subsequent sections.

## Class
* A class is introduced with the identifier `class` followed by an unique id. The id should not include empty spaces and should follow the CamelCase convention, e.g. `class MyClass`. The id must put in quotation marks if empty spaces are used, e.g. `class "My Class"`. In terms of long class names, an alias can be put right after the id - introduced with as. For instance, `class “LongClassName” as Long`.     



