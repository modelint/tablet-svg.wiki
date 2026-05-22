Tablet is an intermediate graphics rendering layer intended to support the generation of model diagrams such as UML or SysML.

This project is the third iteration of the original Tablet project.

The [first iteration](https://github.com/modelint/tablet) of tablet was implemented on top of a set of python cairo bindings.

The [second iteration](https://github.com/modelint/tablet-qt) was intended as a step toward a python gui using PyQT.

This iteration is a simplified, straight-to-svg implementation.


At the level of a graphics library such as Cairo or PyQt we think in terms of drawing graphics and text on a canvas of some sort.
Here we specify shapes like rectangle, circle, line, etc with borders and fills. We specify text with fonts, colors, sizes, weights and
so forth.

Tablet raises the level of abstraction to diagram specific assets. The user can define a drawing type such as `xUML state machine diagram` and then specify the assets that can be drawn such as `transition`, `state`, `activity compartment`, `transition label`, `activity text`, and so forth. The user also defines various styles that can be applied to these assets for a given presentation style compatible with a given drawing type.

Tablet then translates these assets and presentation styles and to graphic library methods and a device specific coordinate system.

The original Tablet was implemented on top of the Cairo graphics library.

TabletQt, as you might guess, uses the Qt library instead with the PyQt bindings.

But both Tablet implementations serve the same purpose with the same functionality.

A model diagramming client such as my Flatland diagram generator is completely insulated from the
specifics of any particular graphics library.

Consequently, the Flatland isn't affected by the migration from Cairo to Qt, which was, of course, the whole point of devising the tablet service.

In the sidebar you will see references both to the documentation and a class model of the semantics used to design both Tablet and TabletQt.
