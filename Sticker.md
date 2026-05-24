Consider the UML class diagram notation where multiplicity and conditionality are expressed as fixed text fields: '0..1', '1..*' and so forth.  These are examples of fixed text that are really not so much text as symbols or notation.  In contrast, the name of a state transition on a UML or SysML2 state machine diagram is variable.

For fixed text notation, we abstract the notion of a _sticker_ that can be applied in various locations on a particular kind of drawing, like a bummper sticker or a sticker decorating the back of your laptop. So you might imagine that a [[Drawing Type]] comes with a little box of stickers that can only be used with drawings of that type.

In our example, the Drawing Type 'UML class diagram' defines various [[Text Asset]]. Ordinarily, a Text Asset represents variable text like a `class name` or an `attribute name`.  But if the Text Asset specifies one or more Stickers, only the sticker text values can be drawn wherever that Text Asset is applied to a [[Layer]].

### Identifiers
1. Name + Asset + Drawing Type

### Attributes

#### Name

The text to be displayed wherever the sticker is affixed.  In our class description example, this would be '0..1', '1..*', etc.

**Type:** Sticker Name -> String

