## Identifying the Problem

When you run into any issues with ReShade, it is important to identify the problem correctly. This page will assist you with that.

### ReShade startup overlay does not show up when the game launches

**Cause:** Something in the installation went wrong. Games will not load ReShade if the DLL is in the wrong location or the wrong rendering API was selected. 

**Solution:** Research again what API the game uses and rerun the installation tool. Note that some games can switch between the rendering APIs such as Red Dead Redemption 2, which supports DirectX 12 and Vulkan. If the game is set to Vulkan in the options, it will ignore any DirectX library. In any case, an online search for this specific game + ReShade usually gives you the required information. This wiki won't cover specific games, because there are too many.

### ReShade

