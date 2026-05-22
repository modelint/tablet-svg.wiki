A line's dash pattern specified as alternating solid and blank segments.

In a future version we could allow multiple consecutive solid/blank pairs to be specified for a wider variety of dash patterns.

### Identifiers
1. Name

### Attributes

#### Name
A descriptive name such as 'wide dash', 'medium dash', 'dotted', or maybe something more functional such as 'imported object' or 'divider'.

**Type:** Line Pattern Name, based on Name

#### Solid
The width of the solid segment.

**Type:** Dash Distance, based on Positive Rational > 0

#### Blank
The width of the blank segment. If the value is zero, then a solid line, i.e. no pattern is specified.

*Note: Yeah, this is a bit of a hack. When more complex line patterns are supported in a future version, we can dispense with this and just define an association class on R8 where the choice of Line Pattern is conditional for any given Line Style.*

**Type:** Blank Distance, based on Positive Rational >= 0