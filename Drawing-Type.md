A pre-defined set of symbols, connecting lines, and fixed text annotated by variable text establish a Drawing Type.


A mix of standard symbols and text combined in to fashion a particular type of drawing is regarded as a Drawing Type. An example might be a certain kind of model diagram, say an `Executable UML Class Diagram`. Drawing Types are not limited to model diagrams, however. A frame of headers, footers and a title block for a certain range of sheet sizes is also a Drawing Type. A set of annotations scattered across a sheet with callout lines might also be a Drawing Type.

By associating each [[Layer]] with a different Drawing Type, you might define a title block frame on a lower 'frame' Layer and then draw your model diagram on the 'diagram' Layer above it, for example.

You can also select a [[Presentation]] for each Layer to define the styles and colors used on that Layer.

### Identifiers
1. Name

### Attributes

#### Name
A name indicating the purpose and size (if there is more than one) of a drawing’s style requirements. Examples could be `xUML class diagram` or `xUML class diagram large` or `OS Engineer Frame D` and so on.

**Type**: Drawing Type Name, based on Name