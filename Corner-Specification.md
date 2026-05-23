A [[Rectangle Presentation]] can appear with four sharp corners, two rounded corners up top, two rounded corners on the bottom, or rounded corners on the top and bottom.

The compartments of a state on a UML state machine diagram provide the motivating case for this feature.

When a state is drawn with only a title and no other compartments, we round all four corners.

If a state is drawn with both a title (name SysML2) and activity (body SysML2) compartment, the title compartment would have rounded corners on the top, but sharp corners on the bottom and vice versa for the activity compartement.  This makes it possible to stack the two compartments rectangles vertically with the appearance of a single rectangle with all four corners rounded.

### Identifiers
1. ID

### Attributes

#### Radius

A value indicating the degree of rounding.  How this is specified varies by drawing platform.

**Type:** Distance

#### Top

The upper corners are rounded if true.

**Type:** Boolean

#### Bottom

The lower corners are rounded if true.

**Type:** Boolean