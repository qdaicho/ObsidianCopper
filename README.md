# Obsidian Copper for FreeCAD

Obsidian Copper is a portable dark theme with icon-only toolbars and an engineering viewport. It ships as a single FreeCAD macro.

## What’s new in 1.7.6

- Restores the full native toolbar groups and uses additional rows to fit them. Grouped command dropdowns, icons, and shortcuts remain native.

## What’s new in 1.7.5

- The viewport information panel has been removed.

## What’s new in 1.7.4

- Sketcher uses FreeCAD’s native grid. When an assembly-linked sketch has **Show Grid** enabled and FreeCAD leaves its grid empty, the macro draws a visual grid on the sketch plane.
- Toolbars keep FreeCAD’s original icons, shortcuts, and grouped command menus. Commands wrap onto additional rows as space allows, with native overflow available for toolbars that cannot fit.
- Run the macro again and choose **Apply master appearance preferences** to reapply the shared appearance defaults.

The viewport includes a depth-tested XY grid and a camera-based ruler. The perspective ruler measures at the camera focal plane. Appearance presets apply to newly created geometry, and Technical mode uses FreeCAD’s native wireframe display.

## Install or update through Addon Manager

1. Open **Edit → Preferences → Addon Manager → Custom repositories**.
2. Add `https://github.com/qdaicho/ObsidianCopper` with branch `main`.
3. Open **Tools → Addon Manager**, refresh the list, and install or update **ObsidianCopper**.
4. Open FreeCAD’s Macro dialog and run `ObsidianCopper_Complete.FCMacro` once to apply the current version and update its startup copy.

The theme and viewport tools return when FreeCAD starts. Running the macro again opens its controls. For manual installation, download the `.FCMacro` file and run it through the same Macro dialog.

Obsidian Copper is available through **Custom repositories**. Listing in FreeCAD’s default catalog requires approval from the catalog maintainers. Version 1.7.4 was tested on FreeCAD 26.3 for Linux.

## Restore the original appearance

Run the macro and select **Restore original appearance and remove theme startup** before uninstalling it. If the control window is unavailable, set `ACTION = 'restore'` near the top of the macro and run it. Restore reinstates the saved appearance preferences and native toolbar layout.
