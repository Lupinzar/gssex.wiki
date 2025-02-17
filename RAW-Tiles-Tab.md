# Overview

The RAW Tiles tab allows you to open any binary file to search for compressed tile graphics. Usually you will open a ROM here, but it could also be a Sega CD save state.

# Visual Controls
* Open File - select a binary file to open.
* Offset (Hex) - the address  in the file to start drawing tiles from. Hexadecimal values.
* Tile Height - 8 or 16. 16 is used for double resolution mode and it uncommon.
* Size - width and height in tiles to render. Set yourself a moderate size window and use keyboard shortcuts to navigate through the file.
* Zoom - controls magnification of the output graphic on screen. Does not affect saved or copied images.
* Palette - selects which palette line to use from the currently selected palette.
* Pivot - toggle button which controls which direction tiles are rendered in. When on/selected, the tiles will be rendered columns first instead of rows. This can help when looking for sprites as sprites are rendered in columns. When off/unselected the tiles will be rendered rows first. Can be useful if you're looking for tiles that are part of the scroll planes. This option also affects the Tile Loupe.
* Previous / Next - If you used the **Find in RAW** button on another tab, this will take you to the previous or next occurrence of the search.
* Save - save the current tiles image to disk without zoom.
* Copy - copy the current tiles image to the clipboard without zoom.

# Main Tiles Area

* Left click - loads the current tile into the Tile Loupe.
* Right click - sets the current offset to the pixel under the mouse cursor. Useful for fixing alignment.

# Tile Loupe
Used for finding and assembling sprites.
* Use the mouse to hover over a tile on the left side of the screen. Left click and that tile will be selected for the Tile Loupe.
* Use the width and height boxes to control the sprite size. Values go from 1-4 on each axis to match what the Genesis is capable of displaying with its hardware sprites.
* Single and Double left right arrow will advance the tile loop forward or backward. Single arrows will change by 1 tile, double arrows will advance by the number of tiles currently selected for the width and height (width multiplied by height). This can be used to rip sprites from raw data fairly quickly.
* Save / Copy can be used to either save the image in the loupe to disk or copy to clipboard. No zoom is applied to these images.

# Keyboard Shortcuts
Note that form controls may interfere with some of these. If the shortcut is not working, make sure to click off any buttons or inputs.

## Tab-wide
| Combo | Result |
| ----- | ------ |
| Ctrl + S | save raw tiles image to disk |
| Ctrl + C | copy raw tiles image to clipboard |
| Ctrl + Shift + S | save Tile Loupe image to disk |
| Ctrl + Shift + C | copy Tile Loupe image to clipboard |

## Main Tiles Area context
**These shortcuts only work if the mouse cursor is over the main image area.**
| Combo | Result |
| ---- | --- |
| Right Arrow | Advance offset forward by 1 byte (2 pixels) |
| Left Arrow | Advance offset backward by 1 byte (2 pixels) |
| Down | Advance offset forward by 1 line of tiles |
| Up | Advance offset backward by 1 line of tiles |
| Shift + Right Arrow | Advance offset forward by 1 tile |
| Shift + Left Arrow | Advance offset backward by 1 tile |
| Shift + Down | Advance offset forward by width x height tiles |
| Shift + Up | Advance offset backward by width x height tiles |
| Ctrl + Right Arrow | Increase width by 1 tile |
| Ctrl + Left Arrow | Decrease width by 1 tile |
| Ctrl + Down Arrow | Increase height by 1 tile |
| Ctrl + Up Arrow | Decrease height by 1 tile |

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
