# The Crispness Menu

Crispy Doom provides many optional features. Most if them are disabled by default, but can get enabled in the Crispness menu.

## Rendering

These options affect the rendering of the internal frame buffer to the game window.

* High Resolution Rendering

  Increase the internal frame buffer's rendering resolution from Doom's original 320x200 to 640x400 pixels (default: on).

* Uncapped Framerate

  Update the frame buffer to the game window as soon as possible and interpolate between frames, instead of updating at Doom's original fixed rate of 35 FPS (default: off).

* Enable VSync

  Synchronize the updating of the frame buffer with the screen's own vertical refresh rate (default: on).

* Smooth Pixel Scaling

  Upscale the frame buffer to the game window's resolution by means of linear interpolation (default: on).

* Force Aspect Ratio

  * 4:3: Force the aspect ratio for the game window to match Doom's intended 4:3 ratio.
  * 16:10: Force the aspect ratio for the game window to match the original frame buffer's 16:10 ratio.
  * off: Allow any aspect ratio for the game window.

## Visual

These features change the visual appearance of the game.

* Colorize HUD Elements
* Enable Translucency
* Smooth Diminishing Lighting
* Apply Brightmaps to
* Colored Blood and Corpses
* Randomly Mirrored Corpses

## Audible

These options change how sound effects are played back.

* Play sounds in full length
* Misc. Sound Fixes
* Sound Channels
* Mono SFX

## Navigational

These features help with navigation within the maps.

* Extended Automap colors
* Show Level Stats
* Show Level Time
* Show Player Coords
* Show Revealed Secrets

## Tactical

These features provide some tactical advantage by adding to the realism of the game.

* Allow Free Look
* Permanent Mouse Look
* Negative Player Health
* Weapon Attack Alignment
* Weapon Recoil Pitch
* Squat weapon down on impact

## Crosshair

These options change the appearance of the "crosshair" aiming aid.

* Draw Crosshair
* Crosshair Shape
* Color indicates Health
* Highlight on target

## Physical

These features change the game physics. **They are forcefully disabled during demo recording and playback as well as network games.**

* Vertical Aiming
* Allow Jumping
* Walk over/under Monsters
* Weapon Recoil Thrust

## Demos

These features provide some additional information when recording or playing back demos.

* Show Demo Timer

  Show a small timer widget in the upper right corner of the screen during demo recording and/or playback.

* Playback Timer Direction

  When the Demo Timer widget is enabled during demo playback, decide whether it counts up the elapsed time since the demo started or the remaining time until it ends.

* Show Demo Progress Bar

  Show a black/white progress bar at the bottom of the screen that fills up from left to right during demo playback.
