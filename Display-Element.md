A unit of text or graphics drawn on a [[Layer]] is a _display element_. And every Display Element is styled based on its defining [[Asset]] and [[Presentation]].

For example, a block of text, a rectangle, or composite symbol are all examples of Display Elements.

Whereas a Symbol or a Rectangle Presentation specifies a thing that _can_ be drawn, a Display Element is a graphical element that has a distinct placement on a Layer and will actually be rendered.

For example, we might have a [[Rectangle Presentation]] that defines a fill color, corner rounding and line style, but no actual placement. But if we want to draw an actual rectangle with those attributes of a particular size at a particular location on a particular Layer, we need to create a Displayed Element.


### Identifiers
1. ID + Layer

Display Elements are numbered uniquely within a Layer.

### Attributes

#### ID

A unique identifier such as E1, E2, ...

**Type:** Display Element ID -> Nominal