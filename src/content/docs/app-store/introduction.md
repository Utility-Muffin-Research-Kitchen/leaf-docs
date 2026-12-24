---
title: App store
description: 'Optional apps, systems, and emulators you can add to Leaf with Pak Rat.'
---

**Pak Rat** is Leaf's on-device store. Some of what it carries are apps, which
launch from the **Apps** tab. The rest add a system or an emulator choice to your
library. For the apps that come with Leaf, see
[Built-in apps](/apps/introduction/). Pak Rat carries themes too, covered in
[Themes](/guide/pak-rat-themes/).

## Systems and emulators

- [J2ME](/app-store/j2me/) - a system for Java phone games.
- [PICO-8 for Leaf](/guide/pico-8/) - browse Splore and play PICO-8 carts
  natively with the runtime you buy from Lexaloffle.
- [ScummVM](/app-store/scummvm/) - a system for point-and-click adventures.

## More games

- [Itch.io](/app-store/itchio/) - browse compatible homebrew and add games or
  soundtracks directly to Leaf.
- [PortMaster](/app-store/portmaster/) - an unofficial PortMaster integration for
  installing compatible native game ports.

## Media

- [Disco Boy](/app-store/disco-boy/) - a music player.
- [Video From Hell](/app-store/video-from-hell/) - a video player for films and
  your recorded gameplay.
- [SDLReader](/app-store/sdlreader/) - a reader for PDFs, comics, ebooks, and
  text.

## Tools

- [Nimbus](/app-store/nimbus/) - a weather app.
- [RAOfflineProxy](/app-store/raofflineproxy/) - earn casual RetroAchievements
  offline and send them when you reconnect.
- [Syncthing](/app-store/syncthing/) - keep game saves and optional save states
  in sync with your other devices.

## Installing an app

Open **System** with the **MENU** button, go to **Actions**, then choose
**Pak Rat**. Pick what you want and install it over Wi-Fi.

An app appears in the **Apps** tab and launches like any game. A new system
appears with your other systems. A new emulator appears under **Core** in the
options of the systems and games it can run.

Pak Rat only offers what your Leaf can run. If something on this page is missing
from Pak Rat, [update Leaf](/guide/updating/).

### Installing without Wi-Fi

You can install some apps by hand: the ones whose page links to a releases page
under Credits.

1. On a computer, open the app's releases page and download the file for your
   device. Its name ends in `mlp1-xylem.pak.zip` for a Miniloong Pocket 1, and in
   `rgdsplus-xylem.pak.zip` for an RG DS Plus.
2. Unzip it, and copy the `.pak` folder to the SD card: into `Apps/mlp1/` for a
   Miniloong Pocket 1, or `Apps/rgdsplus/` for an RG DS Plus.
3. On the device, press **MENU** and choose **Actions > Rescan Library**.

## Removing a pak

Removing a pak that added a system or an emulator takes that system or emulator
away on the next rescan. Your files under `Roms/`, `Images/`, `BIOS/`, `Saves/`,
`States/`, and `.userdata/` stay on the card.
