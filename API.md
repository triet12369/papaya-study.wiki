# Rotate views
**Description:** swap the viewports clockwise

**Usage:** call `window.papayaContainers[index].viewer.rotateViews()`, the viewports will swap accordingly.

**Prerequisite:** the papayaContainer must be initialized.

# Ruler tool
**Description:** add **a** Ruler into the main Viewport

**Usage:** 

* set `window.papayaContainers[index].preferences.showRuler` to `"Yes"`
* call `window.papayaContainers[index].viewer.drawRuler()`