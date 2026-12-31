---
title: Moving to a new SD card
description: Move a Leaf 1.0 card to a new SD card, bringing your games, box art, saves, settings, and library across.
---

To move from one Leaf 1.0 card to another, set up the new card with Install
Leaf, then copy your folders across, hidden ones included. Coming from Leaf 0.14
or older? Follow [Moving from Leaf 0.14](/guide/moving-from-0-14/) instead.

:::caution[Your PSP saves and library live in hidden folders]
PPSSPP keeps its saves inside `.userdata/`, and Leaf keeps your favorites,
recents, playtime, per-game settings, and RetroArch settings inside `.umrk/`.
Both start with a dot, which hides them in **Finder** and, by default, in
Windows **File Explorer**.

Show hidden files before you copy anything. In Finder press
**Command-Shift-Period**. In File Explorer turn on
**View > Show > Hidden items**.
:::

## What to copy

Don't copy `.system/` - the new card already has a fresh copy from installing
Leaf. Copy everything else from the top of the **LEAF** drive:

| Folder | What's in it |
|---|---|
| `Roms/` | your games |
| `Images/` | box art |
| `Saves/` | in-game saves |
| `States/` | save states |
| `BIOS/` | BIOS files you supplied |
| `Cheats/` | cheat files |
| `Themes/` | themes you added |
| `Apps/` | apps you installed from the app store |
| `Music/` `Videos/` | your media |
| `Screenshots/`, `Recordings/` | your captures |
| `.userdata/` | hidden - PSP saves and memory stick, PortMaster data, app settings, logs |
| `.umrk/` | hidden - your library (favorites, recents, playtime, box-art links, per-game core and performance choices), RetroArch settings, custom shaders |

A second card needs nothing. Games on it keep their own `Roms/`, `Images/`,
`Saves/`, and `States/` on that card, and only the card Leaf boots from holds
`.umrk/` and `.userdata/`. See
[A second SD card](/guide/games/#a-second-sd-card).

## 1. Back up the old card

Shut the device down cleanly before you take the card out, so nothing is copied
mid-write. Put the old card in a computer and copy your folders off the **LEAF**
drive, hidden folders included.

On macOS or Linux:

```sh
rsync -a --progress /Volumes/LEAF/ ~/leaf-card-backup/
```

On Windows, show hidden items and copy the folders from **LEAF** into a backup
folder.

## 2. Set up the new card

Follow [Install Leaf](/guide/install/) with the new card, and let Leaf start
once. Then turn the device off.

## 3. Copy your folders across

Put the new card in your computer (or
[connect over USB](/guide/games/#copy-games-over-usb)) and copy your backed-up
folders to the top of the **LEAF** drive, hidden ones included:

```sh
for d in Roms Images Saves States BIOS Cheats Themes Apps Music Videos \
         Screenshots Recordings .userdata .umrk; do
  [ -e "$HOME/leaf-card-backup/$d" ] && rsync -a --progress \
    "$HOME/leaf-card-backup/$d" /Volumes/LEAF/
done
```

Finder or File Explorer works too - select every folder in the table above,
hidden ones included, and copy them to the top of **LEAF**.

## 4. Start the new card

Eject the card properly, put it in the powered-off device, and turn it on.

You land in Leaf with your games, box art, saves, save states, favorites,
recents, playtime, and per-game settings as they were. Everything reconnects as
long as your `Roms/` folders and filenames are unchanged.

Join your Wi-Fi network, pair your Bluetooth devices and turn on
[SSH](/guide/settings/#ssh) again. The old card keeps those outside the **LEAF**
drive, so they don't come across.

Keep the old card until you're happy. Nothing here changes it, so you can put it
back in at any time. If something doesn't come across, ask in the
[Leaf Discord](https://discord.gg/q5F7cZ7KRp) before you erase it.

## Starting fresh, but keeping your saves

If you're moving to clear out settings, leave `.umrk/` and `.userdata/` behind -
but copy these folders back, or your PSP and native PICO-8 saves stay behind:

```text
.userdata/mlp1/ppsspp/           PSP memory stick, saves, and states
.userdata/mlp1/pico8/            native PICO-8 progress and settings
```

Starting fresh this way costs you your favorites, recents, playtime, per-game
core and performance choices, and your RetroArch settings and custom shaders.
Box art is safe - the image files live in `Images/`, and Leaf pairs them back up
with your games on the first scan.
