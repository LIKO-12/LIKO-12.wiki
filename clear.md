# clear
`clear [color=0]`

## Parameters

* **color** : index (0..15) of a color in the current [palette](palette) (defaults to 0)

## Description

This function clears/fills the entire screen using **color**. If no parameter is passed, index 0 of the palette is used.  

The function is often called inside _draw() or _update(), clearing the screen before each frame, but this is not mandatory.  If you're drawing to the entire screen each frame (for example with sprites, the map or primitive shapes) there is no need to clear the screen beforehand. 