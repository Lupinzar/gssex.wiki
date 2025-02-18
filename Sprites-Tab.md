# Overview

The Sprites tab allows you to extract the Genesis hardware sprites, or render a group of sprites.

# Top Section - Individual Sprites
* Sprite Table - gives information about each hardware sprite. Checking **Hide** will exclude the sprite from Sprite Group rendering.
* Save - save the currently selected hardware sprite to disk.
* Copy - copy the currently selected hardware sprite to the clipboard.
* Find in Raw - If you have a binary file loaded in the RAW Tiles tab, this will search for the sprite's tile data in the loupe in the opened file. Note that some games use compression for graphics and you might not get any results.

Click on a line in the Sprite Table to display that individual sprite in the frame to the right of the table. Sprites in the table that are greyed out represent hardware sprites that are not in the draw list (they are never linked to). These will not appear in the Sprite Group rendering, but you can still select them individually.

# Bottom Section - Sprite Group (Sprite Layer)
* Tile Margins - If selected instead of the background color filling the whole sprite group render, it will only outline the tile area that sprites occupy.
* Trim - Selects the trim logic used for the sprite group render. See table below for descriptions.
* Save - save the Sprite Group image to disk.
* Copy - copy the Sprite Group image to the clipboard.

# Trim Modes
| Mode | Description |
| ---- | ----------- |
| None | No cropping. Sprite group represents off-screen areas. |
| Screen | Crop to screen output size. |
| Sprites | Crop image to only rendered sprites. Useful for capturing *meta* sprites that use multiple hardware sprites. Cropped area is based on tile dimensions, not pixels. |

# Keyboard Shortcuts
Note that form controls may interfere with some of these. If the shortcut is not working, make sure to click off any buttons or inputs.

| Combo | Result |
| ----- | ------ |
| Ctrl + S | save selected individual sprite to disk |
| Ctrl + C | copy selected individual sprite to clipboard |
| Shift + Ctrl + S | save Sprite Group image to disk |
| Shift + Ctrl + C | copy Sprite Group image to clipboard |