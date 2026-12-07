# Obsidian Copper for FreeCAD

A single FreeCAD macro with the Obsidian Copper theme, original FreeCAD icons, an adaptive XY grid, a projection-aware scale ruler, and live view information.

Open and run `ObsidianCopper_Complete.FCMacro` through FreeCAD's Macro dialog. The theme and viewport tools start together and return on FreeCAD startup. Run the macro again to open its controls.

Viewport settings include the grid plane height, Gunmetal and Titanium defaults for new geometry, and FreeCAD's native Technical wireframe inspection mode. These appearance modes are alternatives. The perspective ruler measures at the camera focal plane.

To undo the installation, select **Restore original appearance and remove theme startup**. You can also set `ACTION = 'restore'` at the top of the same macro and run it. The macro uses saved appearance preferences in FreeCAD's user data directory to restore the previous settings.

## Install through Addon Manager

Add `https://github.com/qdaicho/ObsidianCopper` with branch `main` under **Edit → Preferences → Addon Manager → Custom repositories**. Open **Tools → Addon Manager**, refresh the list, and look for **ObsidianCopper**. After installing, run the macro from FreeCAD’s Macro dialog.

The repository includes the FreeCAD macro manifest. Listing in the default Addon Manager catalog requires acceptance by FreeCAD's catalog maintainers.
