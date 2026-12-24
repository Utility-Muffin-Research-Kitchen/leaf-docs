---
title: Recording
description: Record video of any game on Leaf with a button combo. Clips are saved to the SD card and turned into MP4s small enough to share.
---

A button combo records the game you're playing, with its sound, to the SD card.
When you leave the game, Leaf makes an MP4 of it that plays on a phone, in a
browser, and in Discord. It works in RetroArch and in the standalone emulators.

## Turning it on

Recording is off by default. Go to **Settings > Hotkeys & Rumble > Hotkeys** and
turn on the **Recording** row.

The **Recording Hotkey** row on the same page puts the shortcut on another
button, or turns it off. See [Hotkeys](/guide/playing/#hotkeys).

## Recording a game

Hold **MENU** and tap **R1** to start, and do the same again to stop. Leaf shows
**Recording** when it starts and **Recording saved** when it ends. The first
message is in the clip too.

Leaf's in-game menu and the game switcher pause the recording, so they aren't in
the clip. The menu that a standalone emulator brings itself is.

A recording also ends when you leave the game, when the screen turns off, and
when the device sleeps or shuts down. What you recorded is saved.

## What gets recorded

A clip shows the whole screen the way you see it, with shaders, bezels, and
overlays. On an RG DS Plus that's the top screen. With a
[TV](/guide/settings/#a-tv-on-the-hdmi-port) connected, it's the picture on the
TV.

The sound is the game's own. The volume you play at doesn't change it, and you
can record with the sound turned all the way down.

## Where clips go

Clips are in the `Recordings` folder at the top of the **LEAF** drive. Filenames
include the game's name, the date, and the time.

The `.mkv` file is the recording itself. The `.mp4` next to it is made after you
leave the game, and takes a few seconds for each minute you recorded. If you
start another game first, Leaf goes on with it afterwards.

To copy clips to a computer or phone, use
[USB](/guide/games/#copy-games-over-usb) or
[Central Scrutinizer](/apps/central-scrutinizer/).
[Video From Hell](/app-store/video-from-hell/) plays them on the device.

## Splitting long clips

**Split Over 10MB** is on by default. A clip too big for Discord's free upload
limit becomes numbered parts, `-part1.mp4`, `-part2.mp4` and so on, of about 25
seconds each. Turn it off to always get one file.

## Keeping the original

**Keep Original** is on by default and keeps the `.mkv` beside the MP4. Turn it
off to save space: the original is then deleted once its MP4 is complete.

## Leaf says it can't record

- **This needs a newer xylem** - update the system in
  **System > Actions > System Update**. See [Updating](/guide/updating/).
- **Your SD card is full** - delete or move some files. A recording that fills
  the card stops by itself, and what it has is saved.
