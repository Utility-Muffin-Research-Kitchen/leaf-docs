---
title: Moving from Leaf 0.14
description: Start with a new Leaf 1.0 card and bring your games, box art and saves across from your Leaf 0.14 card.
---

Leaf 0.14 gets no more updates, and Leaf 1.0 starts with a new card. Your games
and saves come along, and the settings of the old Leaf stay behind. Your old card
isn't changed, so you can put it back in at any time.

There are two ways to move. The New Card app does it on your device, and you don't
need a computer. You can also do it by hand with a computer, starting at
[step 1](#1-make-the-new-card).

:::caution[Save in your DS, Dreamcast and Saturn games first]
These systems have a new emulator in Leaf 1.0, and it can't load the save states
of the old one. Open each game you're playing from a state, and save inside the
game.
:::

## Move with the New Card app

[New Card](/app-store/new-card/) is an app for Leaf 0.14. It downloads Leaf 1.0,
makes the new card in the second slot, and copies your games and saves to it. You
need a card of 16 GB or more, your charger and Wi-Fi. Everything on the new card gets
erased.

1. On Leaf 0.14, install **New Card** from
   [Pak Rat](/app-store/introduction/#installing-an-app).
2. Put the new card in the second slot and connect the charger.
3. Open **New Card** from **Apps** and
   [follow its steps](/app-store/new-card/#make-your-card).

You can then skip steps 1 to 5 below. For a Saturn or Nintendo 64 game you want to go
on with, you still choose the old emulator yourself, as in steps 6 and 7. New Card
doesn't move ports, apps, settings and accounts. To bring the saves of your ports,
see [step 2](#2-copy-your-folders).

## 1. Make the new card

Follow [Install Leaf](/guide/install/) with another card, and start Leaf once.
Then turn the device off.

## 2. Copy your folders

Put the old card in a computer and copy these folders to the computer, or
straight to the **LEAF** drive of the new card. Skip the ones you don't have.

| Folder | What's in it |
| --- | --- |
| `Roms/` | your games |
| `Images/` | box art |
| `Saves/` | saves |
| `States/` | save states |
| `BIOS/` | BIOS files you added |
| `Cheats/` | cheat files |
| `Themes/` | themes you added |
| `Music/`, `Videos/` | your media |
| `Screenshots/`, `Recordings/` | your captures |

Don't copy `.system/`, `.umrk/`, `.userdata/` or `Apps/`. They belong to the old
Leaf. Install your apps again from
[Pak Rat](/app-store/introduction/#installing-an-app).

You start without your old favorites, recents, playtime and per-game settings.
Join your Wi-Fi network and sign in to your accounts again too.

**Old saves.** Look in `Saves/` on the old card for save files, such as `.srm`,
that aren't in a folder. Early versions of Leaf put them there. If you haven't
played such a game in a while, start it once on the old card before you copy.
Leaf 0.14 then puts a copy of its save where the new Leaf looks. The same goes
for save states that sit directly in `States/`.

**Ports.** Leave `Roms/PORTS/` out. Leaf 0.14 changed the scripts in it to run on
the stock firmware. Install [PortMaster](/app-store/portmaster/) on the new card
and download your ports there again. Most ports keep their saves, and the game
files you added, in their own folder in `Roms/PORTS/`. Copy those from the old
card afterwards.

**A second SD card** needs no copying. Put it in the second slot as it is, and
install the ports on it again too.

## 3. Bring your PSP and PICO-8 saves

These are in hidden folders. Show hidden files first: in Finder press
**Command-Shift-Period**, in File Explorer turn on
**View > Show > Hidden items**.

**PSP:** copy `SAVEDATA` and `PPSSPP_STATE` from this folder on the old card to the
same folder on the new one:

```text
.userdata/mlp1/ppsspp/config/ppsspp/PSP/
```

Copy only those two folders. The others hold settings of the old card.

**PICO-8:** if you use [native PICO-8](/guide/pico-8/), copy everything except
`config.txt` from `.userdata/mlp1/pico8/` on the old card to the same folder on
the new one. Make the folder if it isn't there. `config.txt` holds paths of the
old system, and PICO-8 makes a new one. Then install **PICO-8 for Leaf** from Pak
Rat again.

## 4. Bring your Nintendo DS saves

Nintendo DS games now run in **DSperate**. It copies your old save the first time
you start a game, and leaves the old file as it was.

- **Fun DraStic** kept its saves in `Saves/NDS/`, so you already have them.
- **DraStic** kept them in a hidden folder. Copy the `.dsv` files from
  `.umrk/mlp1/drastic/backup/` on the old card to `Saves/NDS/` on the new one.
  Don't rename them.

A save only belongs to a game when it has the game's whole name. Leaf 0.11 cut
long names short. If a save isn't found, give it the name of the game file, such
as `My Long Game Name (Europe).sram` for `My Long Game Name (Europe).nds`.

## 5. Bring your Dreamcast saves

Dreamcast games now run in **Flycastrophe**, which has VMUs (memory cards) of its
own. Copy `vmu_save_A1.bin` from `Saves/Flycast/` to `BIOS/dc/flycastrophe/` on
the new card. If that folder already has one, keep a copy of it first.

You can also stay with the old emulator for a game: press **X** on it, choose
**Core**, and pick **Flycast Standalone**. It finds its saves in `Saves/Flycast/`.
Do the same for a Naomi or Atomiswave game to keep its high scores.

## 6. Finish your Saturn games

Saturn games now run in **Yabadabadoo**, which doesn't read the saves of
YabaSanshiro. To go on with a game, press **X** on it, choose **Core**, and pick
**YabaSanshiro Standalone**.

Then check `Saves/YabaSanshiro/` on the new card. If it has a folder named
`yabasanshiro`, copy the `backup.bin` in that folder to `Saves/YabaSanshiro/`,
where the emulator looks for your saves. That one file holds the saves of all your
Saturn games, so if `Saves/YabaSanshiro/` already has one, keep a copy of it first.

## 7. Finish your Nintendo 64 games

Nintendo 64 games now run in **arqN64**, which doesn't read the saves of the old
emulator. To go on with a game, press **X** on it, choose **Core**, and pick
**Mupen64Plus Standalone**. It finds its saves in `Saves/N64/` and its save states
in `States/Mupen64Plus Standalone/`, which you copied in step 2.

If you played a game in **Mupen64Plus Next** on the old card, you can go on in
arqN64. Copy the game's `.srm` file from `Saves/Mupen64Plus-Next/` to
`Saves/arqN64/` on the new card, before you start the game there.

## What else is different

- **Exit to Stock** is gone. Take the card out and turn the device on to use the
  stock firmware.
- SSH works with a key, without a password. See
  [SSH](/guide/settings/#ssh).
- The second card can be exFAT.
- [Recording](/guide/recording/) works in the standalone emulators too, and clips
  show the screen as you see it, shaders included.
- With a TV connected, the picture is on the TV alone. To keep it on the device as
  well, set [HDMI Output](/guide/settings/#a-tv-on-the-hdmi-port) to **TV and
  Screen**.
