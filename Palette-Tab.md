gssex operates with two palette sets at any time. The first is the set of palettes from the savestate opened. The second is the Global Palette which can be user defined. gssex allows switching between these two at any time by clicking the palette icon on the top menu bar.

# State Palette
This palette set represents the current color ram of the savestate loaded. If no save state is loaded the swatch will be all black. You can right click on an individual color to copy it over to the Global Palette to the same index location. This palette is read-only.
* Export - Brings up a file save dialog to save palette to disk.
  * JSON - basic array of RGB values. This can be re-imported into gssex at a later date.
  * Image - save a swatch of the palette as a PNG file.
* Clipboard - copies a swatch image of the palette to the clipboard
* Copy All to Global - Copies the entire State Palette into the Global Palette

# Global Palette
This palette is a sort of "clipboard" or holding palette where you an capture the palette of a particular state and apply it to others. This is helpful in locking palette cycling to a certain state. But its use is not limited to that. Unlike the State Palette you can click on any color to edit the value. Any RGB color can be used. You are not limited to the Genesis color gamut.
* Export - Brings up a file save dialog to save palette to disk.
  * JSON - basic array of RGB values as an array. This can be re-imported into gssex at a later date.
  * Image - save a swatch of the palette as a PNG file.
* Clipboard - copies a swatch image of the palette to the clipboard.
* Import - load a JSON file previously exported with gssex.
* Restore Default - resets this palette to the default that is loaded upon start up of the tool.