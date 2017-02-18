I'm hoping to sum up some issues and fixes for Civ6 under Linux (and possibly MacOS) on this page

### Black screen when meeting leaders

Any time you meet a new civ, you only see a black screen, and nothing displays until you press escape or randomly click. My best guess is that the graphics aren't loading correctly, but the interface is, as you can trigger the mouse-over sound effects from buttons if you get lucky. To fix this, make sure that leader animations are not set to disabled. It seems like any setting other than disabled is ok

### Game minimises when focus is lost

This is an artefact of using SDL. To disable this, right click on the game in Steam, and go into Properites. Select the "Set Launch Options..." button and enter the value

    SDL_VIDEO_MINIMIZE_ON_FOCUS_LOSS=0 %command%

### Game doesn't seem to start

This is a rare one for me. I've only ever managed to trigger it by loading up my computer with CPU-intensive tasks. Check to see if you have anything CPU intensive running that you can pause/quit, and see if that makes a difference.