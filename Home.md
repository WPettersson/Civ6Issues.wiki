I'm hoping to sum up some issues and fixes for Civ6 under Linux (and possibly MacOS) on this page

# How to debug

Run steam from a console, and check the output there for anything relevant when a crash happens.

Go to your $STEAMLIBRARY/steamapps/common/Sid Meier's Civilization VI/steamassests/base/binarlies/linux directory. In there you should have a "core.12345" file. The 12345 will change, and will depend on the process ID of Civ when crashing. You will probably have multiple core files, one for each crash.
Run

     gdb ../../../../Civ6 core.12345

Once gdb has loaded, type `bt` and press enter, then copy + paste that backtrace here.

# Where do I put mods?

    ~/.local/share/aspyr-media/Sid Meier's Civilization VI/Mods

### Black screen when meeting leaders

Any time you meet a new civ, you only see a black screen, and nothing displays until you press escape or randomly click. My best guess is that the graphics aren't loading correctly, but the interface is, as you can trigger the mouse-over sound effects from buttons if you get lucky. To fix this, make sure that leader animations are not set to disabled. It seems like any setting other than disabled is ok

### Game minimises when focus is lost

This is an artefact of using SDL. To disable this, right click on the game in Steam, and go into Properites. Select the "Set Launch Options..." button and enter the value

    SDL_VIDEO_MINIMIZE_ON_FOCUS_LOSS=0 %command%

### Game doesn't seem to start

This is a rare one for me. I've only ever managed to trigger it by loading up my computer with CPU-intensive tasks. Check to see if you have anything CPU intensive running that you can pause/quit, and see if that makes a difference.