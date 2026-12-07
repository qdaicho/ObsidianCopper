# Obsidian Copper for FreeCAD

Obsidian Copper is a portable dark theme with icon-only toolbars and an engineering viewport. It ships as a single FreeCAD macro.

## What’s new in 1.6

- Toolbars keep FreeCAD’s original icons and place commands on additional rows as the window narrows. Grouped toolbar commands appear as individual icons.
- Spreadsheet color pickers and other specialized controls remain available through toolbar icons that open their native controls.
- One master appearance profile sets the toolbar icon size, viewport and selection colors, lighting, navigation cube, and other shared appearance defaults. Run the macro again and choose **Apply master appearance preferences** to reapply the profile.

The viewport includes a depth-tested XY grid, a camera-based ruler, and live view information. The perspective ruler measures at the camera focal plane. Appearance presets apply to newly created geometry, and Technical mode uses FreeCAD’s native wireframe display.

## Install or update through Addon Manager

1. Open **Edit → Preferences → Addon Manager → Custom repositories**.
2. Add `https://github.com/qdaicho/ObsidianCopper` with branch `main`.
3. Open **Tools → Addon Manager**, refresh the list, and install or update **ObsidianCopper**.
4. Open FreeCAD’s Macro dialog and run `ObsidianCopper_Complete.FCMacro` once to apply the current version and update its startup copy.

The theme and viewport tools return when FreeCAD starts. Running the macro again opens its controls. For manual installation, download the `.FCMacro` file and run it through the same Macro dialog.

Obsidian Copper is available through **Custom repositories**. Listing in FreeCAD’s default catalog requires approval from the catalog maintainers. Version 1.6 was tested on FreeCAD 26.3 for Linux.

## Restore the original appearance

Run the macro and select **Restore original appearance and remove theme startup** before uninstalling it. If the control window is unavailable, set `ACTION = 'restore'` near the top of the macro and run it. Restore reinstates the saved appearance preferences and native toolbar layout.
