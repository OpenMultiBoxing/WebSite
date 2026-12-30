# Open MultiBoxing online HELP

_Note that this page isn't fully updated yet and is still more or less the original WowOpenBox help._

## Basic information
![Window Layout](https://wowopenbox.org/sshotWindowLayout.png)

1. Use the "Window Layout" UI to setup your Windows automatically. And you can tweak the intelligent auto layouts by:
    + Dragging any window to reposition it
    + Resize it by dragging the orange bottom right corner
    + Toggle "Stay on top" by clicking on the text
    + Use the snap to grid feature to constraint the position
    + Use the arrow keys for precise movement by 1 pixel

1. _and/or tweak it using:_ Manual Setup (from main window):

    1. Manually select the Size you want your next window to be(*)

    1. Manually select the position you want it to be at(*)

    1. While the Window Layout is open, the main window follows it: click (or move, resize) a window in the layout and its number, size, position and stay on top show in the main window; type an exact size or position there and press `Enter` to see it in the layout. Nothing changes for real until "Save and Apply" in the layout (or "Update" in the main window for that one window); closing the layout without saving discards the changes.

    1. Decide if that window should stay on top of others. you can use a hotkey (default `Ctrl-Shift-T`) to toggle that setting on the fly.(*)

1. Use the Bnet launcher to start your wow windows so you don't need to type your password, OMB will make them borderless automatically for you, but check in game resolution options to avoid pixelization (100% Render Scale, Correct window size). See also the `launchwow*.bat` files in the OMB zip file (the Microsoft Store version puts them in your `Documents\OpenMultiBoxing` folder): they start several WoW windows at once, without Battle.net, so you log in each window. For the password, use File > "Text broadcaster..." ("Clipboard copy/paster..." in older versions): type it once (only `*` show) and click Broadcast to type it in all the windows, or Copy and `Ctrl-V` it in each. Read [LaunchWoW.txt](https://github.com/OpenMultiBoxing/OpenMultiBoxing/blob/main/LaunchWoW.txt) first: each window's WoW settings start as a copy of your current ones, so set up WoW (Windowed mode, graphics...) before the first use.

1. OMB since version 4.1 will automatically capture and place the windows in their respective position for you (you can turn that option off in the Option menu). Since v10.1.0 it fills the lowest free window number first: a game restarted after its window was closed (shown as "lost") gets its number back, and a window you "Forget" (right click in the list) moves to a lower free number if there is one, otherwise it stays out of OMB. Otherwise, press the "Capture" button or use its hotkey (default `Ctrl-Shift-C`). If you want to manage other games than World of Warcraft, see the ['Other Games' section below](#other-games)

1. Press a hotkey to change which window gets the keyboard input: default key are `Ctrl-F1` for Wow 1, `Ctrl-F2` for Wow 2, etc.. or rotate between windows with hotkeys to focus the next window (defaults to `Ctrl-Shift-N`) and previous window (defaults to `Ctrl-Shift-P`). Hotkeys can be changed in File > "Hotkeys..." (see [below](#hotkeys)).

1. Press a hotkey to bring window N to the main (1) window: default `Ctrl-Shift-F2` will swap 1 and 2,  `Ctrl-Shift-F3` for swapping 1 and 3, etc... Or rotate the swap between all windows by repeatedly pressing `Ctrl-~` for forward swap or `Ctrl-Shift-~` for backward swap.

1. You can toggle the overlay on/off at any time using the default hotkey `Ctrl-Shift-O` or the checkbox on the main window. The "Overlay config" button next to it changes how it looks and:
    + "Clickable overlay": click a window's number to make it the main one (window 1's number swaps to the next window, its broadcast indicator turns broadcasting on/off).
    + "Click to swap all area on windows 2+" (with Clickable overlay on): the whole area of windows 2+ becomes clickable (darkened by the overlay) and a click anywhere in one swaps it to the main window, but you can't click inside those windows anymore. The [Mirrored layout](#mirrored-layout) is now the better way to click to swap: clicking a mirror swaps instantly, without covering anything.

1. If you want to use the optional key **broadcasting**, `Ctrl-Shift-R` is the default hotkey to toggle it on/off. Enter which keys should be excluded from broadcasting in the entry box (default is all keys are broadcasted except for W S A D, see the [FAQ entry](https://github.com/WowOpenBox/WowOpenBox/wiki/FAQ#what-special-key-names-can-i-use-in-the-round-robin-key-list) for complete list of special key names).

1. You can remap keys, so if you press say `F` in the current main window, `T` is sent to others, by addding `F:T` in the key remapping section of the UI.

1. You can **skip** some windows from key and mouse click broadcasting (e.g. keep OMB 4 and 5 out of it): check "Skip" and pick the windows in its dropdown. Once windows are picked, `Ctrl-Shift-E` toggles between broadcasting to all windows and skipping them. The skip follows the window, not its position, so a skipped window swapped into the main spot still gets nothing broadcast.

1. **Broadcast delay** (since v11.7.0): the other windows get the broadcast keys and mouse clicks a little later, each at its own random time (between the delay and 3 times the delay), so your characters don't all act at the exact same moment. Set a hotkey for "Broadcast delay toggle" in File > "Hotkeys..." to turn it on and off. The first time it's 250 ms; to use another time, change `broadcastDelay` (in ms) in your settings (see [Settings](#settings)). While it's on, the broadcast indicator shows ⏱.

1. **Rotate** a key between the windows (a.k.a. round robin), e.g. to take turns with a stun or a fear: hold Right Shift and press that key several times. See [Rotate](#rotate) below for the Rotate hotkeys and the Rotate bar.

1. **Profiles**: save different setups, for instance one per window layout (a big main window with smaller ones vs. a full screen main window), with File > "New Profile...", then change the Window Layout and "Save and Apply". Switch between them in the Profile menu or cycle through them with `Ctrl-Shift-L` (next) and `Ctrl-Shift-Alt-L` (previous). Profile > "Profiles in rotation..." picks which profiles are cycled through (all but Default by default). Default is a profile too, with its own settings: saving another profile doesn't change it (before v11.1.2, Default became a copy of the last saved profile).

*: You can change all settings at any time and they will be saved, per window index when you click "Update" or "Save and Apply" in the Window Layout GUI.

### Window Layout options

With "Auto" checked, the layout is redone on any change; nothing changes for real until "Save and Apply".

- The slider sets the number of areas of the layout. Without "Auto", lowering it hides the areas past that number, and the mirrors of those windows in the preview; raising it shows them back.
- "Same size for all": all the windows the same size. Otherwise one big main window with smaller ones around it, which also use the columns or rows a fixed aspect ratio leaves free (v11.4.0+): e.g. at 4:3 on a 16:9 monitor, 9 windows fit at the sizes 6 had.
- "One row/col for small windows": all the small windows in one row (or column).
- "Main at bottom": the main window at the bottom of the screen instead of the top.
- **"2 big" (windows)** (v11.4.0+): two big windows side by side, e.g. tank and healer, the others smaller below them (all in one row with "One row/col for small windows"). On 2 monitors, the second big window is the same size as the main one, on the other monitor with the small ones around it. On 3 or more, the 2 big ones are alone on the 2 smallest monitors.
- **Fixed spots** (v11.5.0+): each window keeps its own spot and the main window gets an extra area, so checking it adds an area (the layout then shows Main, OMB 1, OMB 2...). A swap sends the previous main window back to its spot, instead of the 2 windows exchanging their places. Best with the [Mirrored layout](#mirrored-layout): each spot always shows its own window, dimmed while it's the main one. Not with "All Stacked".
- "All Stacked" and "Mirrored": see [Mirrored layout](#mirrored-layout).

<p align="center">
<a href="sshot_fixed_spots.jpg"><img src="sshot_fixed_spots.jpg" alt="OMB Fixed spots with the Mirrored layout" width="100%"></a><br>
7 windows with Fixed spots and Mirrored: window 5 is the main one, its own spot (right) shows it dimmed.
</p>

### Hotkeys

File > "Hotkeys..." shows all the hotkeys. Click one and press the new key combination (`Esc` cancels), right click clears it. A key combination already used by another hotkey is cleared from that one. Changes apply and are saved right away; Undo (or `Ctrl-Z`) goes back, up to how the hotkeys were when the window opened. If another application already uses some hotkeys, OMB opens that window with them in red so you can pick different ones.

<p align="center">
<img src="sshotHotkeys.png" alt="OMB Hotkeys window">
</p>

### Rotate

Since v11.3.0, OMB can send a key to one window after another (a.k.a. round robin), e.g. so each of your characters takes its turn with a stun (War Stomp...) or a fear. Each key has its own turn. Swapping windows, Reset all or restarting OMB starts the turns again. Windows that are skipped (see "Skip" above) are left out.

- **Right Shift** (while broadcasting is on): hold Right Shift and press a key several times. It can be any key, even one that isn't broadcast, like A. Each press goes to the current window as Right Shift + that key, which WoW treats as just the key. From the second press on, it also goes to one other window: the next window, then the one after, and so on. When it's the current window's turn again, that press only goes to it (with 5 windows: presses 1, 6, 11...). To use another key than Right Shift, click the "Rotate Modifier:" button in the main window and press the Shift, Ctrl or Alt key you want. Right click that button to turn it off.
- **Rotate hotkeys**: File > "Hotkeys..." has a Rotate section with 5 rows. In each row, pick a hotkey, type the key it sends (e.g. `9`) and, if you like, a name (e.g. `Stomp`). Each press of the hotkey sends that key to only one window, taking turns: first the current window, then the next one, and so on. These work even when broadcasting is off.
- **Rotate bar**: check "Show the Rotate bar" in the Hotkeys window, or File > "Rotate bar". It is a small bar that stays on top, with a button for each Rotate row. Each button shows the name, the key and the window whose turn is next. Click a button to send its key to that window. Right click a button to start its turns again. The ⚙ button opens the Hotkeys window.
- **Any key** (in the Rotate bar): click "⟳ Any key". Until you move the mouse out of it, every key you type, with its Shift, Ctrl or Alt, goes to only one window, taking turns for each key. When the mouse leaves it, the keyboard goes back to the window you were in.

### Mirrors

Since v10.0.0 (needs the v10 or newer `.exe`, an older one running an updated OMB shows a message with a link to download it), mirrors are live copies of an area of a game window, shown anywhere on screen at any zoom: e.g. a bigger minimap, a target frame or the portraits of the small windows next to the main one. They are drawn by Windows (no slowdown) and stay live even when the window they copy is covered by another one.

- The "Mirrors" button of the main window (or File > "Mirrors...") opens the Mirrors window. While it is open you are in **edit mode**: mirrors have a colored border and can be changed.
- "Add a mirror": click the game window to copy from (in a stacked layout, bring the one you want to the front first), then drag a rectangle around the area. The new mirror shows next to it at its actual size (1:1).
- In edit mode:
   - Drag a mirror to move it.
   - Drag one of its sides or corners to extend or shrink the copied area (the zoom stays the same).
   - Mouse wheel to zoom in/out, by steps (1/3, 1/2, 1, 1.5, 2, 3...).
   - Right click for: "Select area again...", the Zoom submenu (shows the current zoom), the Opacity submenu, "Stay on top", "Mouse goes to the source window", "Click or focus follows mouse focuses the source window", the source window, "Delete" and "Done editing".
- A mirror shows the window it was taken from, wherever that window currently is in the layout (when that window goes back to a small position, the mirror shows the same area of it, just less sharp). Pick "Source: main window" in its right click menu to have it show whichever window is in the main position instead. The zoom shown in the menu is relative to the source window at its current size.
- Outside of edit mode, a mirror acts like that area of its source window (v10.3.0+): mouse moves (hover highlights, tooltips), all clicks (left, right, middle, held or dragged) and the mouse wheel (e.g. minimap zoom) go to the same place in that window, even when it's covered or stacked under the main one. Uncheck "Mouse goes to the source window" in its right click menu to have mouse clicks go to the window under the mirror instead (that's how mirrors made with older versions start). By default the keyboard focus stays where it is; since v11.1.0, check "Click or focus follows mouse focuses the source window" in the right click menu to give it to the source window when you click the mirror or, with focus follows mouse on, as soon as the mouse enters it (with focus follows mouse off, Windows doesn't let us change the focus on mouse moves alone). Such a mirror catches the mouse, so with "Mouse goes to the source window" off, clicks on it no longer go to the window under it.
- Opacity (v11.1.0+): right click > Opacity (100% down to 30%) makes a mirror see-through, so you still see what's under it. The mouse works the same at any opacity.
- "Show mirrors" in the Mirrors window shows/hides them all. There are also "Show/hide mirrors" and "Mirrors edit mode toggle" hotkeys, unset by default (set them in File > "Hotkeys...").
- Mirrors are saved with the profile.

### Mirrored layout

Since v10.1.0 (also needs the v10 or newer `.exe`), check "Mirrored" in the Window Layout window, then "Save and Apply": all the game windows are stacked at the main position, under the main window, and the other positions of the layout show live mirrors of them instead of the actual windows.

- Swaps are instant: windows are never resized, the new main window just comes on top.
- Click a mirror to make that window the main one; the mouse moves to the same spot in it.
- If a position's aspect ratio differs from the main window's, its mirror keeps the proportions with black bars (use the "Same" or a fixed aspect ratio to avoid them).
- Stay on top applies to the mirrors (the stacked windows never cover the main one).
- Mouse click broadcasting works: clicks in the main window are repeated in the stacked windows. With "Mouse broadcast: track movement" (Options menu, on by default) the mouse movement is sent to them too, e.g. for menu highlights and tooltips in the mirrors, or targeting area spells.
- Focus follows mouse only applies to the main window. When you need the actual windows (e.g. to click directly in a small one), keep another profile with the same layout but not mirrored and switch to it with the profile hotkeys.
- When you exit OMB, the mirrors go away so the windows stacked under main are put back in their (small) layout positions; the setting stays on and they get stacked again the next time OMB starts.
- The setting is saved with the profile.

### Settings

Your settings are saved in `OpenMultiBoxingSettings.tcl` (and `OpenMultiBoxingSettings<profile>.tcl` for profiles) in the same folder as OpenMultiBoxing (`Documents\OpenMultiBoxing` for the Microsoft Store version); File > "Open settings folder" opens it. Almost everything can be changed in OMB's windows and menus, but you can also edit them with File > "Edit raw settings...": that opens the editor Windows uses to edit `.tcl` files (usually Notepad) and a small window with a "Reload settings" button to click once you saved your changes in the editor (also in the File menu). Hotkeys are the `hk,...` entries.

Make sure to also explore the File, Option etc menus (menu bar is at the top of the window) and read mouse over tooltips present in most UI elements of OMB.

<p align="center">
<a href="sshot11_0_light.png"><img src="sshot11_0_light.png" alt="OMB 11 Screenshot (light)"></a>
</p>

### Appearance (dark mode)

Since v11.0.0, in the Option menu: "Appearance: same as Windows" (the default: follows Windows' app mode, Settings > Personalization > Colors > "Choose your app mode", also when you change it while OMB runs), "Appearance: light" or "Appearance: dark". Dark mode applies to all the OMB windows: title bars, menus, dialogs and message boxes ([screenshot](sshot11_0.png)). The choice is saved in your settings (`appearance`: `auto`, `light` or `dark`).

Use File > "Text broadcaster..." to **broadcast** text to all your windows. Check "Auto open text broadcaster at startup" in the Options menu to always have it open. When it's open, it comes in front once all your game windows are captured: just type your password and press Enter.

## Mouse control

The "Focus follows mouse" checkbox turns on the Windows "Activate on hover" accessibility feature (Settings > Accessibility > Mouse) and sets its delay to instant (0 ms, while the Windows slider's minimum of 1 is 100 ms and its default of 5 is 500 ms). You can change that delay with `mouseDelay` (in ms) in your settings (see above). If you already use "Activate on hover" on your own, OMB leaves it alone until you check the box. Your own setting (on or off, and its delay) comes back when you uncheck the box, while paused (mouse outside the game windows) and on exit. To keep it on after exiting (e.g. to play without OMB running), uncheck "Restore focus follow mouse on exit" in the Option menu: the next time OMB starts, the checkbox is on, and unchecking it (or exiting with that option checked again) turns it off.

Whether hovering also brings the window to the front is the "Mouse auto foreground window" option in the Option menu (same as Windows' "Move window to top when activating for mouse hover").

There is a "Track Mouse" (and stop tracking) button (and hotkey, default `Ctrl-Shift-Alt-M`, changed from before for consistency with broadcast as Ctrl-Shift-R) to track coordinates to help doing pixel perfect placement of your windows

You can toggle the focus follow mouse behavior using a hotkey (default `Ctrl-Shift-F`)

You can turn on Left and Right Mouse Click **broadcasting** using the checkbox or the hotkey (default `Ctrl-Shift-M`). Pressing both mouse buttons (ie movement), or leaving any button held for more than half a second (ie camera changes) or having W key held will prevent click broadcasting.

## Other Games

Use Game > "Add game window title..." to add your game's window title; the dialog shows which windows currently match. Use `*` to match any text, e.g. `Game version:*` matches both `Game version:1.2.3` and `Game version:1.2.4`.

Use the Game menu to select your Game and/or check the Capture using foreground window:

<p align="center">
<img src="https://wowopenbox.org/sshot_game_menu.PNG" alt="Game Menu screenshot">
</p>

Read the help text mouse over tooltip:

<p align="center">
<img src="https://wowopenbox.org/sshot_capturefg.png" alt="Capture foreground screenshot">
</p>

You must click your game window and use the capture hotkey (`Ctrl-Shift-C` by default, changeable in settings) to use that mode; after which your game name should be recorded in the Game menu and you can stick to normal Auto Capture (Options Menu).

## Multiple PCs support (network keys/mouse broadcasting)

Select "Listen for other OMB connections" in the options menu on the main computer. Select "Connect to..." in the File menu on the other computers, type the main computer's name. On the main computer, accept the connection request from the other computers.

From then on, mouse or keyboard broadcasting from main will be cloned and repeated on all the connected other PCs.

There is also an option in the Options menu ("Mouse broadcast: track movement", on by default) to carry mouse movement to other PCs.

The bottom of the main window shows the network status: on the main computer, the number of connected remote PCs; on a remote PC, a "Pause input from ..." checkbox while connected to the main one (to temporarily ignore what it sends).

How a remote PC applies what it receives depends on its captured windows:
- No captured window: full screen mode, keys go to the system (focused window) and mouse moves/clicks are scaled to the primary monitor.
- One window (not skipped): keys, mouse clicks and movement go to that window.
- Several windows: keys and mouse clicks are repeated in each (not skipped) window; mouse movement is ignored as the mouse can't be in several places at once.

## Need more help? Report a problem? Suggest a new feature?

Make sure you are running the latest [release](https://github.com/OpenMultiBoxing/OpenMultiBoxing/releases)

Check if your [issue](https://github.com/OpenMultiBoxing/OpenMultiBoxing/issues/) or suggestion has already been report and if not make a new detailed one

Check the [FAQ](https://github.com/WowOpenBox/WowOpenBox/wiki/FAQ)

Reach out on <a href="https://discord.gg/SMGvEeb"><img src="https://wowopenbox.org/discord.svg" alt="Discord" align="center" height="24pt"></a>
