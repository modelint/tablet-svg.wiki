There are two kinds of layers you might add to a Tablet, predefined and custom.

### Adding a predefined layer

A predefined layer is a built in name and rendering order that can be associated with new drawing content.

Even though the layer is predefined, you must explicitly *instantiate* or add it before you can start drawing Elements on it.

```
frame_layer = my_tablet.add_layer(name='frame', presentation='default', drawing_type="OS Engineer large frame")

ImageE.add(layer=frame_layer, resource_path=Path("mint_logo_medium.png"),
                   lower_left=Position(1150, 50), size=Rect_Size(10, 10))
```
Here we instantiate the predefined `frame` layer which is just below the already instantiated `diagram` layer.
We then use the ImageE (Image Element) class to load the Model Integration logo from a png file onto that layer.

In the first line above, we specify the predefined `frame` name and then provide a yaml defined Presentation named `default` and a Drawing Type, also yaml defined, named `OS Engineer large frame`. You can find both of these in the [drawing_type.yaml](https://github.com/modelint/tablet-qt/blob/main/src/tabletqt/config/drawing_types.yaml) file.

The Presentation defines all of the Assets that can be used on this Layer. The Drawing Type happens to be a border inset by about 1/2 inch all the way around the Layer with a title block consisting of multiple rectangles for meta data fields in the lower right corner of the `frame` Layer.  All of this will be rendered before the `diagram` content is rendered.

The add_layer method returns a reference to the instantiated Layer that you can use as input to any element add methods for adding content to the layer. In our example, we specify the returned value, frame_layer, as input to the ImageE.add method.

In fact, you don't really need the returned value as you could just look it up by name as shown:

```
ImageE.add(layer=my_tablet.layer['frame'], resource_path=Path("mint_logo_medium.png"),
                   lower_left=Position(1150, 50), size=Rect_Size(10, 10))
```

In order of rendering, the predefined layers are: 'sheet', 'grid', 'frame', 'diagram', 'scenario', 'annotation'

When you first create a Tablet, the `diagram` layer is instantiated automatically. That's because the primary content, the model diagram, should be drawn there.

Underneath the diagram layer you have:

The `sheet` layer is intended for any color or texture or other background patterns that you might wnat to draw to texture the sheet.

The `grid` layer is a diagnostic grid or any other pattern that you might draw to calibrate locations on the tablet.

The `frame` layer is where you should draw your title block, border frame, your organization's logo and so forth.

You aren't required to use them as intended or at all, but if you want to draw content underneath your model diagram, you can use any combination of these layers.

Above the diagram layer you have:

The `scenario` layer where you can might draw cases or instance specifics. For example, let's say you create a state machine for an elevator door. You could draw visualizations of two separate door instances, say door 1 and door 2 above or next two the states they might assume. Door 1 might be in the closing state while door 2 is opening.  The door images would probably be drawn with some other application, saves as png files and then imported as image elements onto the `scenaro` layer.

The `annotation` layer is for miscellaneous notes that you might want to display on or next to your diagram elements.

Again, you don't have to use either of these layers as intended. And if you want more than two layers above your diagram layer you will need to add custom layers.


### Adding a custom layer

Here we add a custom layer that is not predefined:

```
my_tablet.add_layer(name='review', presentation='default', drawing_type="standard review notes")

my_tablet.TextE.add_line(layer=my_tablet['review'], asset='status comment', lower_left=Position(417, 229), text='Acceptable')
```

The user must first edit the yaml config files to provide the drawing type, presentation, and assets that apply to the user specified Drawing Type. The name `review` is chosen to name the Layer which will be drawn after all instantiated predefined Layers and any custom Layers that may have been added by the user.

In the next line, a Text Element is added to this custom layer. The Asset must be referenced in the drawing_types.yaml file and defined in the [text_styles.yaml file](https://github.com/modelint/tablet-qt/blob/main/src/tabletqt/config/text_styles.yaml).
