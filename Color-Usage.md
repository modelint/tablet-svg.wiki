By default, a closed shape may be filled in with a color based on the shape’s definition as an Asset within a Presentation. An Asset representing an xUML class compartment in a default Presentation, for example, might get a white fill.

But the user may designate some special usage for that shape and pass along a usage name. This usage name will be mapped to some predefined color. So whenever a shape asset is marked for a Color Usage, the associated color is looked up and used as the shape fill instead of any Closed Shape Fill that would normally have been applied.

### Identifiers
1. Name

### Attributes

#### Name
A name indicating usage of a shape asset such as ‘error’, ’normal’, ‘specification’, ‘timer’ etc.

**Type:** Color Usage Name, based on Name