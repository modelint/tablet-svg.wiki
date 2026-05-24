Any given [[Drawing Type]] specifies the kinds of text or graphics that might be drawn on it. Each kind of thing that can be drawn is referred to as an _asset_. 

A `class name` might be an Asset defined for the drawing type `Executable UML Class Diagram`, for example.

A `solid dot` might be an Asset defined for an `Executable UML State Machine Diagram`. 

The Asset abstraction makes it possible to define the various presentation characteristics such as font size or color fill that can be used to render any associated Elements defined by that Asset. Thus, all `class names` with the same Presentation will be rendered with a common style.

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
