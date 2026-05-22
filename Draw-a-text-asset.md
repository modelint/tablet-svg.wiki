Text Assets are placed using the TextElement class as shown:

```
TextElement.add_block(layer=my_tablet.layer['diagram'], asset='transition name', lower_left=Position(500, 500),
                              text=['Floor requested', 'going( dir: Direction )'])
```

Here we place text associated with a state transition by specifying the lower left position of a text block along with a list of strings.

The strings are displayed from the first to last line in the list moving top to bottom with the lower left position marking the lower left corner of the bottom of the text block which is also the position of the lowest line of text displayed. As always, the user specifies the position in tablet, not device coordinates.

The Asset, `transition name` in this example will be used to index into the Layer's Presentation to determine the font display properties.