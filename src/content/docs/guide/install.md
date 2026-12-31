---
title: Install Leaf
description: Put Leaf on an SD card for the Miniloong Pocket 1, and start it for the first time.
---

Leaf runs from an SD card, with an operating system of its own called xylem. You
write one file with both in it to the card, and Leaf installs itself the first
time you turn the device on.

## What you need

- A Miniloong Pocket 1.
- A microSD card of 16 GB or more. Writing it can erase everything on it, so use a
  new card or copy your files off it first. A card that already has xylem
  [only needs the Leaf ZIP](#the-card-already-has-xylem).
- A computer with a card reader.
- A program to write the card:
  [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on Windows, Mac or
  Linux. [macUSB](https://www.macusb.app/) 2.6 or later on a Mac and
  [Rufus](https://rufus.ie/) on Windows work too.
- The card image, `Leaf-<version>-card-mlp1.img.xz`, from
  [Leaf's latest release](https://github.com/Utility-Muffin-Research-Kitchen/Leaf/releases/latest).

## Steps

1. Turn the device on once without a card and run the stock **system update** until
   it says it's up to date. Older stock firmware can skip the card and start by
   itself.
2. Write the image to the card. In Raspberry Pi Imager, choose **Use custom** at the
   bottom of the **OS** list and pick the `.img.xz` file. You don't have to unpack it
   first. macUSB needs the unpacked `.img`, under **Tools > Write a Raw Image to a
   Drive**. If your computer then offers to format the card, say no.
3. Put the card in the main slot of the device, and turn it on. The screen says
   **Installing Leaf**, and after about two minutes Leaf starts. Leave the device
   on until then. If the stock firmware starts instead, leave the card in and choose
   **Reboot** in its menu.

The first start also turns the rest of the card into a drive named **LEAF**, where
your games go. Windows shows only that drive when you put the card in a computer.
A Mac also shows one named **BOOT**, which you can ignore.

## After installing

- Connect to Wi-Fi so you can update and scrape box art: open
  **Settings > Wi-Fi**.
- Add your games - see [Adding games](/guide/games/).
- Add BIOS files for the systems that need them - see
  [BIOS files](/guide/bios-and-cores/).
- Coming from Leaf 0.14 or older? See [Moving from Leaf 0.14](/guide/moving-from-0-14/).

## The card already has xylem

You don't have to write it again. Choose **System Update** in Leaf, or download
`Leaf-<version>-xylem-mlp1.zip` from
[Leaf's latest release](https://github.com/Utility-Muffin-Research-Kitchen/Leaf/releases/latest)
and copy it to the top of the **LEAF** drive without unzipping it.
[Updating](/guide/updating/) has the steps for both, and says what a card from one
of the xylem betas needs.

## The device starts its stock firmware

- Leave the card in and choose **Reboot** in the stock firmware's menu. The device
  can miss a card when you turn it on, and then find it when it restarts.
- Check that the card is in the main slot.
- Take the card out, run the stock **system update**, and try again.
- Write the card again.

## The screen stays black

Write the card again, and try another card if you have one. If that doesn't help,
ask in the [Leaf Discord](https://discord.gg/q5F7cZ7KRp).

## It says Leaf isn't installed

The card has xylem on it, but no Leaf. That's what you get with the image from
xylem's own releases. Copy the Leaf ZIP to the card, as in
[Update from a computer](/guide/updating/#update-from-a-computer).

If the screen comes back after that:

- The ZIP has to be at the top of the **LEAF** drive, as one file.
- The ZIP has to be the one named `Leaf-<version>-xylem-mlp1.zip`.
- `xylem.log` on the **LEAF** drive says why a ZIP was refused.

A Leaf that needs a newer xylem isn't installed either. The release notes say which
xylem it needs.
