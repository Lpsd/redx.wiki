![](https://i.imgur.com/1JaToJc.png) <br />
<br />
reDX is a Graphical User Interface resource for [Multi Theft Auto: San Andreas](https://mtasa.com/). It is class based (OOP), however you have the choice to use procedural style in your code.

It also features a powerful property listener and event system, allowing you to do some really creative stuff, without much effort or code.

The project is currently in early stages, so expected features may be missing. You can always request a feature by [submitting an issue](https://github.com/Lpsd/redx/issues/new).

### Releases
> There are no stable releases yet, check back later!

### Example code
```lua
local rect = DxRect:new(0, 0, 500, 500)
local child = DxRect:new(50, 50, 100, 100)

rect:setColor(255, 255, 255, 255)
rect:setProperty("draggable_children", true)

child:setColor(255, 0, 0, 255)
child:setParent(rect)
```

### To-do (General)
```
- Animations
- Themes
- SVG layer (https://github.com/multitheftauto/mtasa-blue/pull/2026)
```

### To-do (Classes)
```
- DxWindow
- DxLabel
- DxButton
- DxEdit
- DxCheckBox
- DxSlider
- DxRadio
- DxGridList
- DxProgressBar
- DxTabPanel
- DxTab
- DxComboBox
```

### Element types
* DxRect
* DxScrollBar
* DxScrollPane

### Base class (DxElement) methods
* addEventHandler
* addPropertyListener
* addRenderFunction
* bringToFront
* getAbsoluteClickArea
* getAbsoluteDragArea
* getBounds
* getChildren
* getChildrenByType
* getClickArea
* getDragArea
* getEnumerableType
* getIndex
* getInheritedBounds
* getInheritedChildren
* getInheritedChildrenByType
* getObstructingChild
* getParent
* getParentBounds
* getProperty
* getRootElement
* getType
* isInheritedChild
* isObstructed
* isRoot
* removeEventHandler
* removePropertyListener
* removeRenderFunction
* sendToBack
* setClickArea
* setColor
* setDragArea
* setParent
* setPosition
* setProperty
* setSize
