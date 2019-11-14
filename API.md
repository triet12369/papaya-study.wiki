# Rotate views
**Description:** swap the viewports clockwise

**Usage:** call `window.papayaContainers[index].viewer.rotateViews()`, the viewports will swap accordingly.

**Prerequisite:** the papayaContainer must be initialized.

# Ruler tool
**Description:** add **a** Ruler into the main Viewport

**Usage:** 

* set `window.papayaContainers[index].preferences.showRuler` to `"Yes"`
* call `window.papayaContainers[index].viewer.drawRuler()`

If `window.papayaContainers[index].preferences.showRuler` is set to `"No"`, we need to redraw the viewer to get rid of the ruler. To redraw:

* call `window.papayaContainers[index].viewer.drawViewer(force, skipUpdate)` where `force` and `skipUpdate` are `boolean` type. (Example: `window.papayaContainers[index].viewer.drawViewer(true, true)`