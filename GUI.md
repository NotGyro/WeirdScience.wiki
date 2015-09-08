#GUI
WIP
#IGUIWidget
The basic element of Zettalib's GUI system is called a "Widget." In the abstract, a "Widget" is anything that: 
* Has a gettable and settable position (origin vertex) defining the top-left corner of the element
* Has a width and a height, determining the bounding box of the widget.
    - When a fixed "width and height" don't seem to make sense, think of it in terms of the maximum space that the widget can occupy - so, for an energy gauge, the gauge's graphic will be drawn as being widget.getWidth() by widget.getHeight() when our object is storing the max energy it can.
* Can be given a parent.
   - A child GUI's position is treated as an offset from its parents' position, which in turn if it has a parent is treated as an offset from that recursively right down to the root widget. So: 

    widgetA.setX(100);
    widgetB.setX(-20);
    widgetB.setParent(widgetA);
    widgetA.addChild(widgetB);
    widgetB.getX() //Yields 80

