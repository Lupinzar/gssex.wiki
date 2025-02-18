# Overview

The Tile Maps tab allows you to extract the Genesis scroll planes (layers).

# Visual Controls
* Plane - select which plane to render.
* Render Mode - select a render mode, see table below for descriptions.
* Priority - render Low Priority, High Priority tiles or both.
* Save - save the current tile map image to disk.
* Copy - copy the current tile map image to the clipboard.

# Render Modes
| Mode | Description |
| ---- | ----------- |
| Map | Renders the raw tile map in memory with no scroll or screen cropping. |
| Screen | Renders the tile map as it would appear on screen with scroll and cropped to screen size. Note this is not 100% accurate currently for strange scroll mode combinations. |
| Screen + Scroll Marks | Renders the tile map as with the screen mode, but adds a "ruler" of sorts on the top and left of the image. A narrow strip will have RGB pixels that represent the scroll offset. The R channel represents positive or negative: 0 for positive, 0xFF for negative. G and B channels represent the offset value. |

# Keyboard Shortcuts
Note that form controls may interfere with some of these. If the shortcut is not working, make sure to click off any buttons or inputs.

## Tab-wide
| Combo | Result |
| ----- | ------ |
| Ctrl + S | save tile map image to disk |
| Ctrl + C | copy tile map image to clipboard |