Draw a Rectangle using the following method:

```
from tabletqt.graphics.rectangle_se import RectangleSE
from tabletqt.geometry_types import Rect_Size, Position


RectangleSE.add(layer=my_tablet.layers['diagram'], asset='state name only compartment',
                        lower_left=Position(50, 700), size=Rect_Size(height=20, width=70))
```

The RectangleSE class is a Rectangle Shape Element. When you add an instance, you are putting the draw instructions in the render list of a specific Layer.

In this case, we're drawing on the `diagram` layer. Note that you need to pass a reference to the layer itself and not just the name.

We specify the asset we would like to draw. Here we see a key distinction between a graphics library like Cairo or Qt and our Tablet service. Tablet doesn't really draw a raw rectangle, it draws a rectangular shape element defined by an Asset. The user has already supplied a set of Assets that it would like to draw in a given Drawing Type.

So instead of saying, 'Draw me a rectangle' the user specifies a `state name only compartment` Asset which happens to be rectangular. Consequently, the user must specify the placement with a lower left tablet coordinate and a size.

In this case the lower left corner of the `state name only compartment` will be placed at x=50, y=700. Tablet coordinates are defined in cartesian upper right quadrant values, so the origin is 0,0 in the lower left corner of the Tablet with the top left corner of the Tablet at y = height of the Tablet.