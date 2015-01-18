# Windowing system
The file containing this code can be found [here](../../blob/master/easyServer/res/scripts/menu.js)

## Functions

- getWindowManager
- getWindow
- getWindowWidgetDrag
- getWindowWidgetResize

## WindowManager

The [getWindowManager](../../blob/master/easyServer/res/scripts/menu.js#L16-83) object manages windows.

### getWindowmanager functions:
- `setup(context)`
- `addWindow(windowName, newWindow)`
- `reorderWindow(windowName, id)`
- `click(mousePos, LMB, RMB)`
- `release(mousePos, LMB, RMB)`
- `update()`

## Window

The [getWindow](../../blob/master/easyServer/res/scripts/menu.js#L85-248) object is designed to manage widgets.

### getWindows functions:
- `setup(context)`
- `createBlock(blockName, config)`
- `addWidgit(blockName, widget)`
- `addEnhancement(blockName, enhancement)`
- `getActiveWidget(mousePos, LMB, RMB)`
- `click(mousePos, LMB, RMB)`
- `release(mousePos, LMB, RMB)`
- `arrangeAlongAxis(widgets, pos, ratio, axis)`
- `arrangeAlogCenter(widgets, pos, ratio, axis)`
- `arrangeFree(widgets, pos, ratio)`
- `arrangeAbsolute(widgets, pos, ratio)`
- `arrangeWidgets(widgets, style, pos, ratio)`
- `update()`

