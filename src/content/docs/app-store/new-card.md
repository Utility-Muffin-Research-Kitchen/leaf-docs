---
title: New Card
description: 'Make a Leaf 1.0 card on a Miniloong Pocket 1 that still runs Leaf 0.14, with your games and saves on it and without a computer.'
---

![New Card's list of choices, with the card it found, what is on it now, Copy to New Card chosen for games and saves, and the space and time that takes](/new-card.png)

New Card makes a Leaf 1.0 card in the second slot of a Miniloong Pocket 1 that
still runs Leaf 0.14. You don't need a computer. It copies your games and saves to
the new card, and you can go back to your old card at any time.

:::caution[The card in the second slot gets erased]
Everything on it is gone when you confirm. Your games are on the card in the main
slot, and New Card doesn't erase that one.
:::

## Install

On Leaf 0.14, install **New Card** from Pak Rat; see
[installing an app](/app-store/introduction/#installing-an-app). It appears in
your **Apps** tab. In Leaf 1.0 it isn't in Pak Rat, because you don't need it there.

## Before you start

- Get a card of 16 GB or more, and your charger.
- Connect to Wi-Fi. New Card downloads Leaf 1.0 for you. Without Wi-Fi,
  [copy the files yourself](#you-dont-have-wi-fi).
- Save inside your Nintendo DS, Dreamcast and Saturn games. Leaf 1.0 can't load the
  save states of these systems. New Card reminds you if you have any.
- If you have a second card with games, take it out. New Card copies from the card in
  the main slot only.

## Make your card

1. Put the new card in the second slot and connect the charger.
2. Open **New Card** and press **A**.
3. Press **A** to download Leaf 1.0.
4. Check **Card** and **On It Now**, so you know it's the right one.
5. Choose what happens to your **Games and Saves**. **Copy to New Card** puts them on
   the new card. **Keep on Old Card** leaves them where they are, and your old card
   goes in the second slot afterwards.
6. Press **A**, then hold **A** until the bar is full.
7. When your card is ready, choose **Turn Off** and take out both cards. Put the new
   card in the main slot, and turn the device on. Leaf installs itself, so leave it on
   until it starts.

If you took a second card out, put it back in the second slot.

## What moves

New Card copies your games, box art, BIOS files, saves, save states, cheats, themes,
music, videos, screenshots and recordings. It also brings the PSP, PICO-8, Nintendo DS,
Dreamcast, Saturn and Nintendo 64 saves that Leaf 1.0 looks for in another place.

These don't move:

- **Ports** and their saves. Install [PortMaster](/app-store/portmaster/) and your ports
  again. [Moving from Leaf 0.14](/guide/moving-from-0-14/#2-copy-your-folders) says how
  to bring their saves.
- **Settings, accounts and Wi-Fi networks**, and your favorites, recents and playtime.
- **Apps**. Install them again from Pak Rat.

To go on with a Saturn game, or with a Nintendo 64 game you played in
**Mupen64Plus Standalone**, choose its old emulator under **Core**. The steps are in
[Finish your Saturn games](/guide/moving-from-0-14/#6-finish-your-saturn-games).

## You don't have Wi-Fi

Download these two files on a computer:

- [xylem-mlp1-0.3.img.xz](https://github.com/Utility-Muffin-Research-Kitchen/xylem/releases/download/v0.3/xylem-mlp1-0.3.img.xz)
- [Leaf-1.0.0-xylem-mlp1.zip](https://github.com/Utility-Muffin-Research-Kitchen/Leaf/releases/download/v1.0.0/Leaf-1.0.0-xylem-mlp1.zip)

Copy both to the top of your old card, beside `Roms/`. Don't unpack them. New Card
finds them there and skips the download.

To install New Card itself, download `NewCard.pak.zip` from its
[releases page](https://github.com/Utility-Muffin-Research-Kitchen/Leaf-New-Card-Pak/releases/latest),
unzip it, and copy `NewCard.pak` into `Apps/mlp1/` on your old card.

## The download stops

New Card waits and tries again by itself. If it gives up, or if you press **Stop**,
choose **Go On** the next time, and it continues where it was.

If New Card can't make a safe connection, check the date and time of your device. Wi-Fi
that asks you to sign in first, as in a hotel, doesn't work.

## New Card asks for a charger that's connected

Your device has two USB ports. Use the one that charges it. A computer may not charge
it at all.

## You stopped halfway, or the battery ran out

Put both cards back in, open **New Card** and choose **Go On**. It doesn't copy what is
already there again. The new card doesn't start until it's finished.

## Some files couldn't be copied

New Card says how many it left out. They're still on your old card, and
`.userdata/mlp1/newcard/engine.log` there names them.

## The new card doesn't start

If the stock firmware starts instead, see
[The device starts its stock firmware](/guide/install/#the-device-starts-its-stock-firmware).

## Credits

New Card is open source ([MIT](https://github.com/Utility-Muffin-Research-Kitchen/Leaf-New-Card-Pak)).
It uses `sfdisk` from [util-linux](https://github.com/util-linux/util-linux) and the tools
of [exfatprogs](https://github.com/exfatprogs/exfatprogs) to set up your card.
