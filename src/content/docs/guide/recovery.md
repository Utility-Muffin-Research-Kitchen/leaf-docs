---
title: Recovery
description: Go back to the stock firmware, reinstall Leaf or xylem, and send a report when something is wrong.
---

Leaf and xylem live on the SD card. Nothing on the device itself is changed, so
the card decides what the device starts.

## Use the stock firmware again

**Miniloong Pocket 1:** turn the device off, take out the Leaf card, and turn it
on. Put the card back to return to Leaf.

**RG DS Plus:** turn the device off and swap the Leaf card for the card that came
with it.

That's also how you remove Leaf for good.

## Reinstall Leaf

Copy the Leaf ZIP for your device to the top of the **LEAF** drive and restart,
as in [Update from a computer](/guide/updating/#update-from-a-computer). Your
games, saves and settings stay.

## Write xylem again

xylem tries to keep the **LEAF** drive of a card that already ran it, with your
games, saves, settings and Leaf. Don't count on it: some programs, such as Rufus,
wipe the card before they write. Copy these off the drive first, hidden folders
too:

- your own folders, such as `Roms/`, `Saves/`, `States/`, `BIOS/` and `Images/`
- `.userdata/` - PSP saves and app settings
- `.umrk/` - favorites, recents, playtime and per-game settings

Then follow [Install Leaf](/guide/install/). If the **LEAF** drive was kept, the
Leaf on it starts by itself, and you only need the ZIP for a newer one. If it
wasn't, install Leaf from the ZIP, and copy your folders back after Leaf has
started once.

To start over instead, delete everything on the **LEAF** drive, hidden folders
too, before you write xylem. Install Leaf from its ZIP as on a new card, and copy
your folders back after Leaf has started once.

## The device freezes

Hold the power button until the device turns off. That takes 10 seconds, or the time
you chose in **Settings > System > Force Off Hold**. On the next start Leaf checks the
card and repairs it if it needs to.

## Leaf doesn't start

The device tries again by itself. Give it a minute.

If Leaf still doesn't come up, [reinstall it](#reinstall-leaf). To reach the
**LEAF** drive without Leaf, put the card in a computer, or hold **Volume Up**
while you turn the device on with the cable connected.

## Send a report

1. Connect the device to a computer, and hold **Volume Up** while you turn it on.
   If it froze, hold **Volume Up** and press the reset button instead of turning
   it off, so the report can say what happened.
2. The **LEAF** drive appears on the computer. At the top of it is
   `xylem-report.txt`. It has no serial numbers, names, Wi-Fi networks or
   addresses in it.
3. Post it in the [Leaf Discord](https://discord.gg/q5F7cZ7KRp) and say what you
   were doing. When the problem is inside Leaf, add
   `leaf-xylem-session.log` from the hidden folder `.userdata/mlp1/logs/`, or
   `.userdata/rgdsplus/logs/` on an RG DS Plus.
4. Eject the drive and press any button to go back to Leaf.

If the drive doesn't appear, see
[The computer doesn't see the device](/guide/games/#the-computer-doesnt-see-the-device).
