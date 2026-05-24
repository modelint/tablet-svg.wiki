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
A name that describes the purpose or usage of a text or graphical element in the context of some Drawing Type.

Example Asset names for our state machine diagram example could be `state title`, `activity`, `transition`, `initial pseudo state`, and so forth.

**Type:** Asset Name -> Name -> String

#### Form

The kind of graphic rendered for this Asset.  It establishes what sorts of styles (text, line, fill, etc) that are relevant to that kind of Asset when it comes to defining an [[Asset Presentation]].

**Type:** [ shape | text | symbol ]
