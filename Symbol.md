A Symbol is one or more Paths that together define a drawn element such as a notation icon.

For example, we can define the double solid arrow that the Starr class modeling notation uses
to represent a many unconditional multiplicity as two closed triangular Paths like so:

[[images/symbol-10.png]]

In the example above, we name the Symbol and draw two Closed Paths, each a triangle of the same
size.

When the client application (flatland) requests placement of the Symbol somewhere on a Layer, the 0,0 
bounding box position is placed at the requested coordinates. The client also specifies an angle of rotation,
typically in 90 degree increments, so that the 0,0 position, the arrow head in this case, remains pointing at
the same coordinate with its tail swung around.

[[images/symbol-20.png]]

This kind of rotation is common and that's why the arrows are oriented downward in the Symbol definition so that
the arrowhead points at 0,0. When defining a Symbol it is important to take the anticipated rotation into account.

A common use case for symbols, in fact the motivating use case, is to support
decorations at the end of connectors in the flatland application. So when we want
to decorate the end of a transition in a state machine with an arrow head, the client
application can provide a location and an angle so that the arrow head nicely lines up
with the end of the transition connector path. The same principle works for any decorations
on associations, generalizations, and any other kind of connector path.

### Identifiers
1. Name

### Attributes

#### Name

A descriptive name such as 'final state' or 'M arrow' or 'Mc arrows' (for final state transition, many unconditional or many conditional multiplicity).

**Type:** Name, based on String
