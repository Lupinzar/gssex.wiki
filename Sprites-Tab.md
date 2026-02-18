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
* Show All - shows all valid sprites
* Hide All - hides all valid sprites

# Trim Modes
| Mode | Description |
| ---- | ----------- |
| None | No cropping. Sprite group represents off-screen areas. |
| Screen | Crop to screen output size. |
| Sprites | Crop image to only rendered sprites. Useful for capturing *meta* sprites that use multiple hardware sprites. Cropped area is based on tile dimensions, not pixels. |

# Mouse Controls for Sprite Group (Sprite Layer)
| Combo | Description |
| ----- | ----------- |
| Left Click | Select the current sprite below the cursor in the table. If multiple sprites are below the cursor, continue clicking to cycle. |
| Right Click | Attempts to group the sprite under the cursor with its neighbors that have touching edges. Can make extracting *meta* sprites easier. |
| Shift + Right Click | Same as Right Click, but also includes sprites that overlap, i.e. greedy selection. |

# Keyboard Shortcuts
Listed key combos are defaults and can be changed in the settings tab.

| Keys (Default) | Result |
| ----- | ------ |
| F | save selected individual sprite to disk |
| C | copy selected individual sprite to clipboard |
| Ctrl + F | save Sprite Group image to disk |
| Ctrl + C | copy Sprite Group image to clipboard |