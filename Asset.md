A [[Drawing Type]] is partially defined by the kinds of text or graphics that can appear on any drawing conforming to that type. When we look at a `SysML2 state machine diagram`, for example, we expect to only see graphical symbols appropriate to that standard.

Each kind of thing that can be drawn on a given Drawing Type is referred to as an _asset_. 

A `class name` might be an Asset defined for the drawing type `Executable UML Class Diagram`, for example.

A `solid dot` might be an Asset defined for an `Executable UML State Machine Diagram`.

Remember, though, that a fully rendered [[Tablet]] may consist of multiple [[Layer]]s, and the `SysML2 state machine diagram' could be just one of those Layers. If you define a title block or an annotation Layer for the same Tablet you may see non-standard graphics in the final output, but there will be standards and coherence defined for each individual Layer.


### Identifiers

1. Name + Drawing type

Assets are named uniquely within a Drawing Type.

### Attributes

#### Name
A name that describes the purpose or usage of a text or graphical Element in the context of some Drawing Type.

The name `state name only compartment`, for example, could describe a state on an `xUML state machine diagram` Drawing Type corresponding to a rounded rectangle with a white fill and a `normal: (no dash, width 1, black)` line style.

Or a `transition name` might specify the `p9body: (Palatino, size 9, black ... )` font with a white background.

**Type:** Asset Name -> Name -> String

#### Form

When you create an Asset Presentation for this Asset its either going to be a Shape or Text Presentation. The `state name only compartment` example in the class description above would require one or more Shape Presentations while `transition name` would be styled with one or more Text Presentations.

**Type:** [ shape | text ]
