A pre-defined set of symbols, connecting lines, and fixed text annotated by variable text establish a Drawing Type.

Examples that come to mind are `Executable UML Class Diagram`, `UML State Machine Diagram`, `Sequence Diagram` and so forth.

Drawing Types are not limited to model diagrams, however. A frame of headers, footers and a title block for a certain range of sheet sizes is also a Drawing Type. A set of annotations scattered across a sheet with callout lines might also be a Drawing Type. In other words, the purpose doesn't matter.

A complete diagram (output as a pdf, svg, or some other format) may be a combination of Drawing Types stacked upon one another with one Drawying Type per [[Layer]]. A 'UML State Machine Diagram' drawn on top of a `Title Block Frame' layer with maybe a 'Completion Status' layer at the very top, can all be flattened down in the final output.

You can also assign a [[Presentation]] to each Layer to cutomize the styles, colors, and fonts applied to the rendered elements on that Layer.

### Identifiers
1. Name

### Attributes

#### Name
A name indicating the purpose and size (if there is more than one) of a drawing’s style requirements. Examples could be `xUML class diagram` or `xUML class diagram large` or `OS Engineer Frame D` and so on.

**Type**: Drawing Type Name, based on Name