# Overview

The VRAM tab shows you a graphical representation of the video ram when the state was saved. This renders the raw data in tile format using the currently selected palette set.

# Visual Controls
* Zoom - controls magnification of the output graphic on screen. Does not affect saved or copied images.
* Palette - selects which palette line to use from the currently selected palette.
* Pivot - toggle button which controls which direction tiles are rendered in. When on/selected, the tiles will be rendered in columns first instead of rows. This can help when looking for sprites as sprites are rendered in columns. When off/unselected the tiles will be rendered in rows first. Can be useful if you're looking for tiles that are part of the scroll planes. This option also affects the Tile Loupe.
* Save - save the current VRAM image to disk without zoom.
* Copy - copy the current VRAM image to the clipboard without zoom.

# Tile Loupe
Used for finding and assembling sprites loaded into VRAM.
* Use the mouse to hover over a tile on the left side of the screen. Left click and that tile will be selected for the Tile Loupe.
* Use the width and height boxes to control the sprite size. Values go from 1-4 on each axis to match what the Genesis is capable of displaying with its hardware sprites.
* Single and Double left right arrow will advance the tile loop forward or backward. Single arrows will change by 1 tile, double arrows will advance by the number of tiles currently selected for the width and height (width multiplied by height). This can be used to rip sprites from VRAM fairly quickly.
* Save / Copy can be used to either save the image in the loupe to disk or copy to clipboard. No zoom is applied to these images.
* Find in Raw - If you have a binary file loaded in the RAW Tiles tab, this will search for the tile data in the loupe in the opened file. Note that some games use compression for graphics and you might not get any results.

# Keyboard Shortcuts
Note that form controls may interfere with some of these. If the shortcut is not working, make sure to click off any buttons or inputs.

## Tab-wide
| Combo | Result |
| ----- | ------ |
| Ctrl + S | save VRAM image to disk |
| Ctrl + C | copy VRAM image to clipboard |
| Ctrl + Shift + S | save Tile Loupe image to disk |
| Ctrl + Shift + C | copy Tile Loupe image to clipboard |

## Tile Loupe context
**These shortcuts only work if the mouse cursor is over the Tile Loupe image area.**
| Combo | Result |
| ---- | --- |
| Right Arrow | Advance forward by single tile |
| Left Arrow | Advance backward by single tile |
| Down | Advance forward by width x height tiles |
| Up | Advance backward by width x height tiles |
| Ctrl + Right Arrow | Increase width by 1 tile |
| Ctrl + Left Arrow | Decrease width by 1 tile |
| Ctrl + Down Arrow | Increase height by 1 tile |
| Ctrl + Up Arrow | Decrease height by 1 tile |
