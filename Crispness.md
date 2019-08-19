<!---
Please keep yourself short and precise.
Try not to use more than one sentence to describe a single item.
Please create paragraphs by using indentation and lists.
Features with more than a single on/off setting need one indented paragraph (each one holding one sentence) per individual setting.
-->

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

  * 4:3: Force the aspect ratio for the game window to match Doom's intended 4:3 ratio (default).
  * 16:10: Force the aspect ratio for the game window to match the original frame buffer's 16:10 ratio.
  * off: Allow any aspect ratio for the game window.

## Visual

These features change the visual appearance of the game.

* Colorize HUD Elements: colorization of status bar digits and/or HUD messages.
* Enable Translucency: translucent items and/or projectiles.
* Smooth Diminishing Lighting: smoother (32-level instead of Vanilla 16) diminishing of light level with distance from the player.
* Apply Brightmaps to: walls and/or items.
* Colored Blood and Corpses: colorize the blood+crushed corpses for certain monsters and marine corpses.
* Randomly Mirrored Corpses: horizontally mirror the corpses randomly. 

## Audible

These options change how sound effects are played back.

* Play sounds in full length: play e.g. chainsaw start sound without interruption by e.g. its idle sound.
* Misc. Sound Fixes: small sound fixes for situations like using switches/doors repeatedly, etc.
* Sound Channels: number of SFX sounds that can be played simultaneously, 16 or 32 instead of Vanilla 8.
* Mono SFX

## Navigational

These features help with navigation within the maps.

* Extended Automap colors: more diverse and convenient automap color scheme.
* Show Level Stats: kills, items and secrets. This and next info widgets can be shown always or in automap only.
* Show Level Time
* Show Player Coords: possible in automap only to prevent cheating while speedrunning.
* Show Revealed Secrets: report whenever a secret is revealed with or without the count of revealed secrets compared to their total number in the map. 

## Tactical

These features provide some tactical advantage by adding to the realism of the game.

* Allow Free Look: allow looking up/down with keyboard buttons or mouse movement with Mouse Look button held, Spring - for look angle returning to horizontal on key/mouse look button release, Lock - for look angle staying if the key/mouse look button is released.
* Permanent Mouse Look: allow looking up/down with mouse movement without having to hold mouse look button.
* Negative Player Health: not limit the player's health with 0 from below, allowing to estimate the damage that the mortal hit did to the player.
* Weapon Attack Alignment: on attacking, perform alignment of the weapon sprite respective to the screen center - horizontal, former + vertical as close as possible (centered), or let the weapon bob (as it does while the player is walking/running) with full or half amplitude. 
* Weapon Recoil Pitch: on firing, bob the weapon up and the player's view with it (returning in a fraction of a second and due to that, not affecting aim).
* Squat weapon down on impact: squat the player's weapon sprite slightly down on falling from heights.

## Crosshair

These options change the appearance of the "crosshair" aiming aid.

* Draw Crosshair
* Crosshair Shape
* Color indicates Health
* Highlight on target: highlight crosshair with white on pointing at a monster. If enabled, happens even if a direct shot would miss but if it would hit with autoaiming enabled, regardless of Vertical Aiming setting (see below).

## Physical

These features change the game physics. **They are forcefully disabled during demo recording and playback as well as network games.**

* Vertical Aiming

  * Autoaim: Help the player aiming by guiding the shot trajectory towards monsters, as in Vanilla Doom (default).
  * Direct: Aim the shot trajectory exactly into the player's looking direction.
  * Both: As above, but enable "Autoaim" if a shot would miss a monster otherwise.

* Allow Jumping

  * Allow the player to jump (usually bound to the <kbd>/</kbd> key) either "high", as in Hexen, or "low", as in Strife (default: off).

* Walk over/under Monsters

  * Allow the player to walk across monsters' heads or beneath flying monsters (default: off).

* Weapon Recoil Thrust

  * Apply some reverse horizontal momentum to the player when shooting a weapon (default: off).


## Demos

These features provide some additional information when recording or playing back demos.

* Show Demo Timer

  Show a small timer widget in the upper right corner of the screen during demo recording and/or playback (default: off).

* Playback Timer Direction

  If the "Demo Timer" widget is enabled during demo playback, decide whether it counts up the elapsed time since the demo started or the remaining time until it ends (default: off).

* Show Demo Progress Bar

  Show a black/white progress bar at the bottom of the screen that fills up from left to right during demo playback (default: off).
