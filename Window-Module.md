# Window Module
Used to generate a window on the screen, so you can display stuff over.

# Usage

```
local bgMenuMod = require( "scenes.menu.background" ) -- required to reload the home background

group = display.newGroup() -- display group
sceneGroup:insert( group )

local function onExit ()
    -- do stuff when the exit button has been tapped
end

local windowsOptions = {
    onExitCallback = onExit, -- can be omitted
    windowTitle = "Bubbles" -- The displayed title of the window
}

-- load the window in the background
windowMod.init( group, windowsOptions )

```

## extra windowsOptions 
* **showCloseButton**: true or false id you wanna display the close button
* **windowTitle**: the text title of the window
* **fontTitleSize**: size of the title font
* **windowScaleFactor**: the scale of the window asset (1 default) >1=bigger <1=smaller
* **windowForceClose**: destroy the window display item on exit button press 
( not done by default, because the overlay scene will destroy all anyway)