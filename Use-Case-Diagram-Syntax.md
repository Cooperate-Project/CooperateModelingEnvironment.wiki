The parts of the syntax are explained in the following paragraphs. [At the end of the document](#example), there is a complete example of a valid use case diagram that uses many of the mentioned features.

## General elements
* A class diagram always starts with `@start-uscd`, ends with `@end-uscd`, and requires to put a title in quotation marks right after the start tag, e.g. `@start-uscd "My Use Cases"`. In the second place, the default package “RootElement” must be declared with `rootPackage RootElement`. So, the basic structure of a use case diagram looks like the following example:
```
   @start-uscd "My Use Cases"
   rootPackage RootElement
   @end-uscd
```  
* Unique identifiers are used to define core UML elements, for instance, classes, associations, packages, interfaces, etc.
* Indentation are not relevant – everything can be formatted left-aligned. Though, spaces are relevant to distinguish between elements. Strings are not restricted in length and must be put in quotation marks. 


## Example