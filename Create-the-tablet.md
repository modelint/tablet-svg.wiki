## Create a Tablet

Start off by creating a tablet. (You can find examples in the [demo](https://github.com/modelint/tablet-svg/tree/main/src/tabletsvg/demo) directory)

```
from tabletsvg.tablet import Tablet
from tabletsvt.geometry_types import Rect_Size
from pathlib import Path

pdf_output_path = Path(__file__).parent / "working" / "tablet.pdf"  # Where the output pdf will be saved
tablet_size = Rect_Size(17*72, 22*72) # ANSI C 17x22 inch converted to points (height, width)

my_tablet = Tablet(size=Rect_Size(17*72, 22*72), output_file=pdf_output_path, drawing_type="xUML state machine diagram",
                            presentation="default", layer="diagram", background_color='blue steel')
```
### size

The tablet is a finite size, and the idea is to support engineering sheet sizes, though you can choose any size you want.
The size must be specified in points using the Rect_Size named tuple which specifies height and width. The example gives us an ANSI C sheet in landscape orientation. You cannot resize a tablet after it is created.

### output_file

This is a Path object that specifies the destination of the generated pdf file.

### drawing_type

Specifies what kind of drawing you are creating on the initial tablet layer. Here we specify an "xUML state machine diagram" which is a specialization of a standard UML/SysML statechart that supports Executable UML. A number of drawing types come predefined, but it is possible to edit a set of yaml files to define your own.

The list of predefined drawing types can be found in the drawing_types.yaml file in the site installation.

<more to come regarding how these files are made available to the user, how to edit them and so forth. For now, you just have to go look in the site package in the [tabletqt/config directory](https://github.com/modelint/tablet-qt/tree/main/src/tabletqt/config).

Each layer of a tablet is associated with a single drawing type, so you might use more than one in the same tablet. This parameter is specifying an initial diagram type since a tablet must have at least one layer and this is initialized when the tablet is first created.

### presentation

A presentation defines the text and shape styles applied to a given diagram type. In our example, you might have one presentation that puts all the text in a sans serif font with certain sizes for each text element and draws all states with a 2pt border.  Let's call this one 'default'. But then you might define another presentation named 'tiny' where you use a possibly different set of fonts, sizes and make the state borders 1 pt. The drawing type defines what can be drawn (states, transitions, etc) while the presentation defines the styles used to display those elements. Our example specifies a presentation named 'default'.

Again, all this is defined in the yaml files.

### layer

In our example, we choose the predefined 'diagram' layer where our state machine content will be drawn.

A layer is a set of graphic content rendered as a unit. If you use more than one layer, they are stacked vertically so that a layer higher up is rendered on top of the one just below it. You can think of this as a z axis where the bottom layer is at zero going upward.

A common use case to use the predefined 'sheet' layer which is underneath the predefined 'diagram' layer. You can then use a title block drawing type such as 'OS Engineer medium frame' to put the metadata such as title, date, version and maybe your organization's logo on that layer. Think of it as a pre-printed engineering sheet with blank content and little boxes for your meta data fields.

You can then put only the state machine content on your diagram layer inside the frame (leave an inch of space all the away around as a margin, for example).

While you can't edit the order or set of predefined layers, you can define your own.  Each new layer will be placed at the top of the layer stack.


And, yes, the rendering order of predefined layers is also predefined and cannot be changed. Anyway, the

### background_color (optional)

The default background will be white, but you can specify something else using a predefined color name from the [colors.yaml file](https://github.com/modelint/tablet-qt/blob/main/src/tabletqt/config/colors.yaml). You can specify a predefined color or create your own by editing the yaml file.





