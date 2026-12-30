---
title: Install Leaf
description: Put Leaf on an SD card for the Miniloong Pocket 1 or the Anbernic RG DS Plus, and start it for the first time.
---

Leaf runs from an SD card, with an operating system of its own called xylem. You
write xylem to the card, start the device once, and copy Leaf onto the card.

## What you need

- A Miniloong Pocket 1 or an Anbernic RG DS Plus.
- A microSD card of 16 GB or more. Writing xylem can erase everything on it, so
  use a new card or copy your files off it first. For a card that already ran
  xylem, see [Write xylem again](/guide/recovery/#write-xylem-again).
- A computer with a card reader.
- A program to write the card:
  [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on Windows, Mac or
  Linux. [macUSB](https://www.macusb.app/) 2.6 or later on a Mac and
  [Rufus](https://rufus.ie/) on Windows work too.
- Two downloads for your device:

  | Device | xylem | Leaf |
  | --- | --- | --- |
  | Miniloong Pocket 1 | `xylem-mlp1-<version>.img.xz` | `Leaf-<version>-xylem-mlp1.zip` |
  | RG DS Plus | `xylem-rgdsplus-<version>.img.xz` | `Leaf-<version>-xylem-rgdsplus.zip` |

  xylem is on
  [its releases page](https://github.com/Utility-Muffin-Research-Kitchen/xylem/releases/latest),
  Leaf on
  [Leaf's](https://github.com/Utility-Muffin-Research-Kitchen/Leaf/releases/latest).

On a **Miniloong Pocket 1**, start the stock firmware once without a card and
run its **system update** until it says it's up to date. Older stock firmware
can skip the card and start by itself.

On an **RG DS Plus**, the card that came with it holds the only copy of the stock
system. Keep that card, and use another one for Leaf.

## Steps

1. Write the xylem image to the card. In Raspberry Pi Imager, choose **Use
   custom** and pick the `.img.xz` file. You don't have to unpack it first. macUSB
   needs the unpacked `.img`, under **Tools > Write a Raw Image to a Drive**. If
   your computer then offers to format the card, say no.
2. Put the card in the device, in the slot the device starts from, and turn it
   on. On the Miniloong Pocket 1 that's the main slot, on the RG DS Plus the slot
   its own card came in.
3. Wait for the screen that says **Leaf isn't installed**. By then the rest of
   the card has become a drive named **LEAF**.
4. Press the power button to turn the device off, and put the card back in the
   computer. Copy the Leaf ZIP to the top of the **LEAF** drive, not into a
   folder. Don't unzip it.
5. Eject the card, put it back in the device, and turn it on. The screen says
   **Installing Leaf** for about a minute, and then Leaf starts.

Windows shows only the **LEAF** drive. A Mac also shows one named **BOOT**, which
you can ignore.

You can also leave the card in the device for step 4. Turn the device off, then
hold **Volume Up** as you turn it on, until the screen says **USB storage**, and
[connect it to the computer](/guide/games/#copy-games-over-usb).

## After installing

- Connect to Wi-Fi so you can update and scrape box art: open
  **Settings > Wi-Fi**.
- Add your games - see [Adding games](/guide/games/).
- Add BIOS files for the systems that need them - see
  [BIOS files](/guide/bios-and-cores/).
- Coming from Leaf 0.14 or older? See [Moving from Leaf 0.14](/guide/moving-from-0-14/).

## The device starts its stock firmware

This is about the Miniloong Pocket 1, which has stock firmware built in.

- Check that the card is in the main slot.
- Take the card out, run the stock **system update**, and try again.
- Write the card again.

## The screen stays black

Write the card again, and try another card if you have one. If that doesn't help,
ask in the [Leaf Discord](https://discord.gg/q5F7cZ7KRp).

## It keeps saying Leaf isn't installed

- The ZIP has to be at the top of the **LEAF** drive, as one file.
- The ZIP has to be the one for your device: `mlp1` or `rgdsplus` in its name.
- `xylem.log` on the **LEAF** drive says why a ZIP was refused.

A Leaf that needs a newer xylem isn't installed either. See
[Updating](/guide/updating/#update-from-a-computer).
