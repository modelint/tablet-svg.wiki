If a Path does not close into a [[Polygon]] it is an _open path_ which means that it cannot be filled with a color.

Tablet does not support the filling of a non polygon since it allows sloppy specification where such fills might be unitentional.  Instead we would prefer to get the effect by specifying a closed path, but making the line style of one or more of the path segment transparent, though that case is not required yet and is currently unsupported since a [[Shape]] is drawn with a single [[Line Style]].

### Identifiers
1. Name + Symbol + Drawing type

### Attributes

No non-referential attributes.