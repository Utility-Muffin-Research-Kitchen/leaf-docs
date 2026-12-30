---
title: Systems and emulators
description: Which emulator runs each system on Leaf, how to switch, and the controls and setup that are specific to one system.
---

Most systems need nothing beyond a game in the right folder. This page covers the
ones with their own emulator choices, controls or setup. For where games go, see
[Adding games](/guide/games/). For BIOS files, see [BIOS files](/guide/bios-and-cores/).

## Choosing an emulator

Each system has a default emulator, and some have alternates. To switch, press
**X** on a game or a system, choose **Core**, and pick one (see the
[Options menu](/guide/games/#options-menu)). The games stay in the same folder
whichever emulator runs them.

| System | Default | You can switch to |
| --- | --- | --- |
| Game Boy Advance | mGBA | gpSP, arqGBA |
| Nintendo 64 | arqN64 (RetroArch) | Mupen64Plus Standalone, Mupen64Plus Next (RetroArch) |
| Nintendo DS | DSperate | DSperate TATE (MLP1 only), Fun DraStic |
| Saturn | Yabadabadoo (RetroArch) | YabaSanshiro Standalone |
| Dreamcast, Atomiswave, Naomi | Flycastrophe (RetroArch) | Flycast Standalone |
| PlayStation | PCSX-ReARMed | SwanStation, arqPSX |
| PSP | PPSSPP (Vulkan) | PPSSPP (GLES) |
| Amiga | PUAE 2021 | PUAE |
| PICO-8 | FAKE-08 | Native PICO-8 from Pak Rat |

A system appears in the launcher once its emulator is on the device.

Nintendo DS, PSP, and the optional Mupen64Plus Standalone, Flycast Standalone and
YabaSanshiro Standalone emulators run as standalone emulators. In a standalone
session **MENU** opens the emulator's own menu, where its save states and
settings live. Leaf's in-game menu, RetroArch save states and the game switcher
don't apply unless the system's section below says so. Volume keys work as
usual.

PSP, Dreamcast and Nintendo 64 are demanding on this hardware. Whether a game
runs at full speed varies by title, even with the right emulator and BIOS in
place.

Leaf's RetroArch cores are built with a core builder forked from
[spruceOS](https://github.com/spruceUI)'s, which follows
[libretro-super](https://github.com/libretro/libretro-super).

## Game Boy Advance

Game Boy Advance games run in **mGBA**. **gpSP** and
[**arqGBA**](https://github.com/Arqulation/arqGBA), by
[Arqulation](https://github.com/Arqulation), are faster alternates. Zipped
games, in-game saves and save states work in all three.

To try another core for one game, press **X** on that game, choose **Core**, then
pick it. To return to mGBA, choose **mGBA**, or use **Reset Game Overrides**.

Each core keeps its own saves and save states, and the save states aren't
compatible. Don't copy states between cores; switch back to the core that made
the state. arqGBA can go on from an in-game save made in mGBA: copy the game's
`.srm` file from `Saves/mGBA/` to `Saves/arqGBA/`.

Use mGBA when a game fails under another core. Games with an in-game clock work
in gpSP with no setup, but mGBA is the safer choice for clock-based homebrew and
ROM hacks.

In arqGBA, **L2** and **R2** fast-forward while you hold them, and **X** and **Y**
are turbo **A** and **B**. A short startup animation plays before each game. To
turn off the fast-forward or the animation, open **MENU > RetroArch Settings >
Quick Menu > Core Options**, and change **Input > L2/R2 Action** or **System >
Skip BIOS Intro**.

## Nintendo 64

Nintendo 64 games run in [**arqN64**](https://github.com/Arqulation/arqN64), a
RetroArch core by [Arqulation](https://github.com/Arqulation). Leaf's in-game
menu, hotkeys, shaders and save states work as in other RetroArch games, and so
does RetroAchievements.

You can switch a game or the whole system to another choice with **Core**:

- **Mupen64Plus Standalone** can be faster when a game is slow in arqN64. It has
  [its own menu and controls](#mupen64plus-standalone).
- **Mupen64Plus Next** is another RetroArch core to try if a game doesn't work in
  the other two.

To go back, choose **arqN64** again, or use **Reset Game Overrides**.

Each emulator keeps its own saves and save states, so switch back to the one that
made a save instead of moving files between them. arqN64 uses `Saves/arqN64/` and
`States/arqN64/`. Mupen64Plus Standalone uses `Saves/N64/` and
`States/Mupen64Plus Standalone/`.

Mupen64Plus Next is the exception. Its `.srm` saves are the same as arqN64's, so
you can copy them between `Saves/Mupen64Plus-Next/` and `Saves/arqN64/`. Save
states don't move.

### arqN64 controls

| Handheld | Nintendo 64 |
| --- | --- |
| **A**, **B** | A, B |
| **L1**, **R1** | L, R |
| **L2** | Z |
| **R2** held, with **X**, **B**, **Y** or **A** | C-Up, C-Down, C-Left, C-Right |
| **X**, **Y** | C-Left, C-Down |
| Left stick | Control stick |
| Right stick, if there is one | C buttons |
| D-pad | D-pad |
| **START** | Start, when you let go |

Many N64 games only read the control stick. To steer with the D-pad, hold
**START** and press any direction on the D-pad. The D-pad then moves the control
stick, the left stick presses the D-pad, **L1** is Z and **L2** is L. Do it again
to swap back. The choice applies to all N64 games.

### arqN64 options

Open **MENU > RetroArch Settings > Quick Menu > Core Options** to change these.
To keep a change to one game, choose **Manage Core Options > Save Game Options**
afterwards.

- If a game looks or sounds wrong, set **System > Accuracy** to **Fast (HLE)**.
- If a blur or another screen effect lags or glitches, set
  **Video: GL Renderer > Framebuffer Effects** to **Exact**.
- For a sharper picture, set **Video > Resolution** to **2x**. Demanding games
  slow down.
- For rumble, set **Media and Saves > Player 1 Pak** to **Rumble Pak** and
  **Input > Controller Rumble** to **On**. A few games save to a Controller Pak,
  and need **Player 1 Pak** set back to **Controller Pak** to save.

Leave **Video > Renderer** on **GL (Fast, HD)**. The others are slower and less
stable.

### Mupen64Plus Standalone

Mupen64Plus Standalone has the Rice and GLideN64 video plugins and a Leaf overlay
for save states, per-game settings and save-and-quit resume. **A**, **B**, **L1**,
**R1**, **L2** and **R2** work as in the table above. These shortcuts are fixed.
They aren't the configurable [hotkeys](/guide/playing/#hotkeys):

- **MENU** - open the Leaf N64 overlay. Renderer and N64 options live there;
  **RetroArch Settings** doesn't appear.
- **MENU + SELECT** - save the current state and open Leaf's game switcher.
- **A** from the game switcher or recents - resume the saved state.

**Input Mode** decides what the D-pad does:

- **D-Pad**, the default, sends the N64 D-pad.
- **Joystick** steers the N64 analog stick with the D-pad.

Press **MENU** during a game and change it in **Options > Controls > Input Mode**,
or bind **Options > Shortcuts > Toggle Input Mode** to a button. Each game keeps
its own mode.

You can also bind a D-pad direction to any N64 button, such as the C buttons. In
**Options > Controls**, pick **C-Up**, press **A**, then press up on the D-pad. In
**D-Pad** mode that direction then sends C-Up instead of the D-pad, and **R2 + X**
still works too. In **Joystick** mode the D-pad steers the stick and these bindings
rest.

[AlexL](https://github.com/dapass5) made **Input Mode** work on this device.

## Nintendo DS

Nintendo DS games run in **[DSperate](https://github.com/beebono/DSperate)**, a
standalone emulator by [beebono](https://github.com/beebono). It reads `.nds`
and `.zip` files from `Roms/NDS/`, needs no BIOS of your own, and signs in to
RetroAchievements with the account saved in **Settings > Games > Accounts**. On
the RG DS Plus, both Nintendo DS screens show on the device's top screen. The lower
one stays off, in games and in the launcher.

You can switch a game or the whole system to another choice with **Core**:

- **DSperate TATE** (Miniloong Pocket 1 only) stacks the two screens down the
  long side of the display.
- **Fun DraStic**, by [tenlevels](https://github.com/tenlevels), is an
  alternate standalone emulator with screen overlays, themes, and a bundled
  cheats database.

To go back, choose **DSperate** again, or use **Reset Game Overrides**.

Neither emulator needs a BIOS of your own. To use original Nintendo files, see
[BIOS files](/guide/bios-and-cores/#nintendo-ds).

### DSperate controls

| Buttons | What it does |
| --- | --- |
| **MENU** (tap), or **SELECT + START** | Open DSperate's pause menu (use D-pad to move, **A** to confirm, **B** to back out) |
| **MENU** (hold about 3 seconds) | Return to Leaf if the emulator stops responding |
| **SELECT** + another button | DSperate's hotkeys (save state, load state, screen layout) |
| **SELECT + R2** | Fast-forward |
| Analog stick | Move the stylus |
| **R2** / **L2** | Tap the screen / second tap |

Face buttons follow the printed labels.

### DSperate saves and archives

DSperate keeps its battery saves in `Saves/DSperate/` and its save states in
`States/DSperate/`, separate from Fun DraStic.

The first time you start a game that has no DSperate save yet, DSperate copies
an existing DraStic (`.dsv`) or Fun DraStic (`.sram`) save from `Saves/NDS/` on
either card or beside the game, leaving the old file untouched. Save states
don't carry over.

DSperate reads `.nds` and `.zip` files. Launching a `.7z` shows a warning:
extract it to `.nds`, or choose **Fun DraStic**.

### DSperate TATE

Miniloong Pocket 1 only. **DSperate TATE** stacks the two DS screens down the
long side of the display. Turn the Pocket 1 a quarter clockwise with the D-pad at
the top: the D-pad, face buttons, and analog stick turn with it.

Hotkeys stay on their usual buttons: hold **SELECT** and press the D-pad button
pointing right in your hand to cycle layouts. TATE shares DSperate's battery
saves, save states, and settings, keeping only the layout and turned controls
separate, so you can switch between the two mid-game.

### Fun DraStic

Fun DraStic is [tenlevels](https://github.com/tenlevels)'s work: the menus,
overlays, screen layouts and presentation. You can read
[Fun DraStic's source and credits](https://github.com/Utility-Muffin-Research-Kitchen/Fun-Drastic-src);
the front end uses the PolyForm Noncommercial 1.0.0 license.

- **MENU** opens Fun DraStic's own menu.
- Hold **L2** to blow into the microphone.
- The menu follows your Leaf language when that's Spanish, Korean or Chinese, and is
  in English otherwise, thanks to [AlexL](https://github.com/dapass5) and, for
  Korean, [cumasterns-cpu](https://github.com/cumasterns-cpu).
- The **Cheats** page lists the cheats in Fun DraStic's bundled database for the
  game you're playing.
- In-game saves live in `Saves/NDS/`.

## Pokémon mini

Pokémon mini games run through the PokeMini RetroArch core. The console's
buttons map to the handheld like this:

- **D-pad**, **A**, and **B** - the same buttons on the Pokémon mini.
- **R1** - the **C** button.
- **L1** - **Shake**, for games that react to you shaking the console, such as
  nudging the table in Pokémon Pinball Mini.
- **X** - **A** with turbo.
- **SELECT** - the console's **Power** button. Pressing it switches the
  emulated Pokémon mini off, which leaves a blank screen; press **SELECT**
  again to switch it back on.

The first time you start a game it asks you to set the clock. The game keeps
that, along with your progress, in its own save file in `Saves/PokeMini/`, which
is written when you quit the game.

## Saturn

Saturn games run in **Yabadabadoo** through RetroArch, by
[ProRapSuperstarOriginalMaster](https://github.com/ProRapSuperstarOriginalMaster).
It runs `.chd`, `.cue`, `.iso`, `.mds`, `.ccd`, `.m3u`, and `.zip` games from
`Roms/SATURN/`, and needs a real Saturn BIOS in `BIOS/SATURN/` (see
[BIOS files](/guide/bios-and-cores/#systems-that-need-a-bios)). Without a BIOS,
it shows a screen asking for one.

Some games glitch, run slowly, or don't start in Yabadabadoo; its
[upstream release notes](https://github.com/ProRapSuperstarOriginalMaster/Yabadabadoo/releases)
list games known to have problems. **YabaSanshiro Standalone**, by
[devMiyax](https://github.com/devmiyax), is available under **Core** for
those games. It's offered for directly launched `.ccd`, `.chd`, `.cue`, `.iso`,
and `.mds` games; `.m3u` playlists and `.zip` files always run in Yabadabadoo.

In Yabadabadoo, the face buttons follow the shape of a Saturn pad. **Y**, **B**,
and **A**, left to right around your thumb, are the Saturn's A, B, and C
buttons, and **L1**, **X**, and **R1** are its X, Y, and Z:

| Saturn | Handheld |
| --- | --- |
| A, B, C | **Y**, **B**, **A** |
| X, Y, Z | **L1**, **X**, **R1** |
| L, R | **L2**, **R2** |
| Start | **START** |

To move a button for one game or for all of them, open **RetroArch Settings**
in the in-game menu, change it in **Quick Menu > Controls**, and save a remap
file there.

Yabadabadoo keeps in-game saves under `Saves/Yabadabadoo/` and save states under
`States/Yabadabadoo/` on the game's card. They're separate from YabaSanshiro
Standalone's, so switch back to the emulator that made a save instead of moving
files between them.

### YabaSanshiro Standalone

- **MENU** opens YabaSanshiro's own menu, where you can resume, manage its save
  states, change emulator settings, or exit.
- In-game saves are kept under `Saves/YabaSanshiro/` and `.yss` states under
  `States/YabaSanshiro/`. They aren't compatible with RetroArch save states or
  Leaf's state browser, so switch back to the emulator that made a state
  instead of moving it.
- It starts without a BIOS file by default. To use a real one, set **Saturn
  BIOS** in the game or system **Options** menu. See
  [Saturn: choosing a BIOS](/guide/bios-and-cores/#saturn-choosing-a-bios).
- Its **Open/Close CD Tray** picker doesn't read `.m3u` playlists and can miss
  discs that are in the folder. Use Yabadabadoo for multi-disc games.

## Dreamcast, Atomiswave and Naomi

Dreamcast, Atomiswave and Naomi games run in **Flycastrophe** through RetroArch.
Flycastrophe builds on Flycast, by
[flyinghead and contributors](https://github.com/flyinghead/flycast), with speed
changes ported from Deadcast, by
[tyrannotorus](https://github.com/tyrannotorus/emulator-dreamcast-deadcast).
With **Core** you can switch a game or system to **Flycast Standalone**. Each
system keeps its own ROM folder (`Roms/DC/`, `Roms/ATOMISWAVE/` or
`Roms/NAOMI/`); Naomi, Naomi GD-ROM and Naomi 2 all share `Roms/NAOMI/`. BIOS
files for all three go in `BIOS/dc/` (see [BIOS files](/guide/bios-and-cores/)).

### Flycastrophe saves and options

Flycastrophe keeps its saves under `Saves/Flycastrophe/`, its save states under
`States/Flycastrophe/`, and its shared VMUs in `BIOS/dc/flycastrophe/`. To bring
over a Flycast Standalone save, back up both VMU files first, then copy
`vmu_save_A1.bin` from `Saves/Flycast/` into `BIOS/dc/flycastrophe/` while no
game is running. You can delete the `.blocks` files under `Saves/Flycastrophe/`;
they're rebuilt as you play.

Flycastrophe trades some accuracy for speed. If a game looks or sounds wrong,
open **MENU > RetroArch Settings > Quick Menu > Core Options**. Restart the game
after changing **Threaded Audio**, **Parse Thread**, **Fast Vector Math**, or
**Idle Loop Skip**.

- Turn off **Threaded Audio** if sound or timing goes wrong.
- Turn off **Fast Vector Math** if geometry jitters.
- Turn off **Idle Loop Skip** if a game hangs or runs at the wrong speed.
- Turn on **Audio DSP** if reverb or other sound effects are missing. It costs
  some speed.
- Set **Auto Skip Frame** to **Disabled** if you want every frame drawn. The
  default, **Maximum**, can skip up to two frames in a row.
- If a game with lots of see-through effects runs slowly, check that **Group
  Translucent Polygons** is on (it applies to **Per-Strip** alpha sorting, the
  default).

If these options don't help, switch that game to **Flycast Standalone** with
**Core**.

### Flycast Standalone

| Button | What it does |
| --- | --- |
| **MENU** | Open Flycast's own menu: save states, video and controller settings, and exit |
| **SELECT** | Insert a coin in Atomiswave and Naomi games |
| **A**, **B**, **L1**, **X**, **Y**, **R1** | Arcade buttons 1 through 6. Metal Slug 6 uses L1 for grenades |
| **L2 / R2** | Dreamcast left and right analog triggers. Crazy Taxi uses L2 for brake and reverse, R2 to accelerate |

VMU data and saves are kept under `Saves/Flycast/`, and Flycast's save states
under `States/Flycast/`. All three systems share these folders, and they survive
Leaf updates along with your Flycast settings. Flycast Standalone signs in to
RetroAchievements with the account saved in **Settings > Games > Accounts**.

### Naomi and Atomiswave arcade sets

A `.zip` in `Roms/NAOMI/` or `Roms/ATOMISWAVE/` is a MAME/Flycast ROM set, and
its filename is the ID Flycast identifies the game by. Don't rename it to the
friendly title. Leaf shows the friendly title for you, so `doa2m.zip` appears as
**Dead or Alive 2 Millennium**.

A cartridge set is one archive, alongside the matching BIOS:

```text
Roms/NAOMI/doa2m.zip
BIOS/dc/naomi.zip
```

A Naomi GD-ROM set uses its shortname ZIP as the entry you launch and keeps the
CHD in a subfolder with the same shortname:

```text
Roms/NAOMI/ikaruga.zip
Roms/NAOMI/ikaruga/gdl-0010.chd
BIOS/dc/naomi.zip
```

Launch `ikaruga.zip`, not the CHD. Split sets may also need their parent ZIP.
Keep every archive, parent, subfolder and media filename exactly as a compatible
MAME/Flycast set supplies it. Renaming an incompatible dump doesn't make it
compatible.

To look up a title's shortname,
[Flycast's upstream Naomi compatibility list](https://github.com/libretro/flycast/issues/136?timeline_page=1)
has a `romset` column. Its compatibility results come from an older core, so use
it for the names only.

## PlayStation

PlayStation games run in **PCSX-ReARMed**, the fastest of the three cores.
**SwanStation** and [**arqPSX**](https://github.com/Arqulation/arqPSX), by
[Arqulation](https://github.com/Arqulation), are there for games that don't work
in it.

To try another core for one game, press **X** on that game, choose **Core**, then
pick it. To go back, choose **PCSX-ReARMed**, or use **Reset Game Overrides**.

Each core keeps its own saves and save states, and the save states aren't
compatible. arqPSX can go on from an in-game save made in PCSX-ReARMed: copy the
game's `.srm` file from `Saves/PCSX-ReARMed/` to `Saves/arqPSX/`.

arqPSX has a BIOS built in, so it runs without a BIOS file. If there is one in
`BIOS/`, it uses that and shows the console's startup screens before each game. To
skip them, open **MENU > RetroArch Settings > Quick Menu > Core Options**, and set
**System > Fast Boot** to **On**.

In arqPSX, hold **START** and press any direction on the D-pad to swap the D-pad
and the left stick. Do it again to swap back. A short press of **START** reaches the
game when you let go.

arqPSX doesn't open `.cbn`, `.img`, `.mdf` or `.toc` files directly. Start the
game from its `.cue` file, or convert it to `.chd`.

## PSP

PSP games run in **PPSSPP**, a standalone emulator. There are two versions to
pick from with **Core**:

- **PPSSPP (Vulkan)** - the default, and the faster of the two.
- **PPSSPP (GLES)** - a fallback for anything that misbehaves on Vulkan.

Both read the same `Roms/PSP/` folder, and PSP needs no BIOS.

**MENU** opens PPSSPP's own pause menu. Save states, graphics and control
settings, and exiting the game are all in there. Those menus follow Leaf's
language, so setting Leaf to 中文 puts PPSSPP in Simplified Chinese as well. See
[Language](/guide/language/).

The analog stick uses the calibration from
[Joe's Calibrage](/apps/introduction/#joes-calibrage). If the stick drifts or
doesn't reach full tilt in PSP games, calibrate it there instead of inside
PPSSPP.

## NEC PC-98

PC-98 games run through the Neko Project II kai RetroArch core. Leaf turns on
the core's **Arrows** joypad mode, so games that ask you to press a key work
from the handheld without a keyboard:

| Button | Keyboard key |
| --- | --- |
| **D-pad** | Arrow keys |
| **A / B** | **X / Z** |
| **X / Y** | **Space / Left Ctrl** |
| **L1 / R1** | **Backspace / Right Shift** |
| **SELECT / START** | **Escape / Return**. Press **START** at a typical "press any key" prompt |

For a mouse-driven game, open **MENU > RetroArch Settings > Quick Menu > Core
Options** and change **Joypad D-pad to Mouse/Keyboard/Joypad Mapping** to
**Mouse**. The D-pad then moves the pointer, **B** left-clicks, and **A**
right-clicks. Switch it back to **Arrows** for keyboard-driven games.

Change disks from RetroArch's **Disc Control** menu. PC-98 firmware and fonts go
in `BIOS/np2kai/` (see [BIOS files](/guide/bios-and-cores/)).

### PC-98 games that need two disks at startup

Some PC-98 software expects Disk A in the first floppy drive and Disk B in the
second as soon as it starts. Launching Disk A by itself can produce a **Not
ready** message. Keep the images together and add a UTF-8 `.cmd` file in the same
folder, for example:

```text
Dragon Knight 4 Special Disk.cmd
Dragon Knight 4 Special Disk (Disk 1 of 2)(Disk A).fdd
Dragon Knight 4 Special Disk (Disk 2 of 2)(Disk B).fdd
```

The `.cmd` file contains one line. Quote every filename that contains spaces:

```text
np2kai "Dragon Knight 4 Special Disk (Disk 1 of 2)(Disk A).fdd" "Dragon Knight 4 Special Disk (Disk 2 of 2)(Disk B).fdd"
```

The first image is mounted in FDD1 and the second in FDD2. Launch the `.cmd`
entry. Leaf hides the disk files it names, so the game appears only once.

## Amiga

Amiga games run through **PUAE 2021** in RetroArch. You can choose **PUAE**
instead with **Core**. Both come from the
[UAE and libretro teams](https://github.com/libretro/libretro-uae). They keep
separate save and state folders, so return to the same core to continue your
progress. Most games need a Kickstart file in `BIOS/puae/` (see
[Amiga Kickstart files](/guide/bios-and-cores/#amiga-kickstart-files)).

| Button | What it does |
| --- | --- |
| **D-pad** | Joystick |
| **B / A** | Fire buttons 1 / 2 |
| **Left or right analog stick** | Mouse |
| **L2 / R2** | Left / right mouse button |
| **X** | Space |
| **SELECT** (short press) | Toggle PUAE's virtual keyboard. In the keyboard, use the **D-pad** to move, **B** to press a key, **A** for transparency, **X** for Space, and **START** for Return |

Some Amiga games expect a mouse instead of a joystick. Open the virtual keyboard
and choose **J/M**, or change **Quick Menu > Core Options > RetroPad
Joystick/Mouse**.

PUAE 2021 keeps saves under `Saves/PUAE 2021/` and states under
`States/PUAE 2021/`. PUAE uses `Saves/PUAE/` and `States/PUAE/`. These survive
Leaf updates.

### Amiga archives and multiple disks

Keep every Amiga family in `Roms/AMIGA/`: A500, A600, A1200, A4000, CDTV and
CD32. PUAE picks the machine from the content type and from tags in the path
such as `AGA`, `CDTV` or `CD32`. For example, put `CDTV` in the filename or a
parent folder's name when a CD has to boot as CDTV instead of CD32.

- Leaf passes a game's `.zip` or `.7z` to PUAE as it is. If you download a
  collection ZIP holding many per-game ZIPs, unpack the outer one on your
  computer and copy the individual archives across.
- Don't unpack a preinstalled WHDLoad `.lha`; launch the LHA directly.
- Anything a game writes inside a ZIP isn't written back to the archive. When a game has to
  save to disk, use an uncompressed disk image, a dedicated save disk, or a
  WHDLoad LHA.
- Keep one version of one game in each ZIP. PUAE puts every disk image it finds
  in the Amiga's drives, so several versions together often don't start.
- `.ipf` files and loose `.slave` or `.info` files aren't listed.

For a multi-disk game, create a text `.m3u` file with one disk per line and
launch that playlist. Leaf shows the playlist as the game and hides the disks it
names, including entries with labels such as `Disk 1.adf|Game Disk` or ZIP
members such as `Game.zip#Disk 1.adf`. PUAE also understands `#SAVEDISK:Label`
in a playlist. Change disks with **MENU > RetroArch Settings > Quick Menu > Disc
Control**.

### An Amiga game stays on a grey or black screen

Check that the right Kickstart file is in `BIOS/puae/`. See
[Amiga Kickstart files](/guide/bios-and-cores/#amiga-kickstart-files).

### An Amiga game stays on its intro or a page of text

Many disk copies open with an intro that waits for the mouse or a key. Press
**L2** for the left mouse button or **X** for Space. If it asks for another key,
press **SELECT** for the virtual keyboard.

### An Amiga game crashes or looks garbled

The game may need a different Amiga. Add one of these tags to the name of its
ZIP or disk image, such as `My Game (A500+).zip`:

| Tag | What PUAE uses |
| --- | --- |
| `(512K)` | An A500 without extra memory, for some of the oldest games |
| `(A500+)` | An A500 Plus with 1 MB, which needs `kick37175.A500` |
| `(A1200)` | An A1200, which needs `kick40068.A1200` |
| `(CE)` | The same Amiga with exact timing. It takes more power, so the game may run slower |

Use a tag only for a game that needs it. Saves and states are filed under the
game's name, so rename the game before you start playing.

### An Amiga game looks small

An Amiga draws a border around its picture. To hide it, set **Quick Menu > Core
Options > Video > Crop** to **Automatic**. The size of the picture can then
change between screens.

## RPG Maker 2000 and 2003

**EasyRPG Player** runs games made with RPG Maker 2000 and 2003 from
`Roms/EASYRPG/`. An RPG Maker game is a whole folder of files, so give each game
its own folder and copy the folder across as it is:

```text
Roms/EASYRPG/Yume Nikki/RPG_RT.ldb
Roms/EASYRPG/Yume Nikki/RPG_RT.lmt
Roms/EASYRPG/Yume Nikki/Map0001.lmu
Roms/EASYRPG/Yume Nikki/CharSet/
...
```

Leaf lists the game under its folder name, so name the folder after the game.
It launches the game through `RPG_RT.ldb`, which has to stay in that folder with
the rest of the game's files. Don't rename it.

Your progress from the game's own save menu is written into the game's folder,
next to `RPG_RT.ldb` (`Save01.lsd` and so on). Keep those files if you replace
the folder with a newer version of the game. EasyRPG has no save states.

A game packed as a `.zip` or an `.easyrpg` file also works as a single file in
`Roms/EASYRPG/`, and is listed under its filename. EasyRPG can't write inside
those, so the game saves to a folder next to it, such as `Yume Nikki.zip.save`.
Prefer a folder or a `.zip`: ScreenScraper rarely recognizes `.easyrpg` names,
so those games seldom get box art.

For box art, name the image after the folder: `Images/EASYRPG/Yume Nikki.png`.
**Scrape Artwork** searches ScreenScraper by the folder name too, so a folder
named with the game's plain title finds its art most often.

### The RPG Maker RTP

Many RPG Maker games rely on the **RTP** (Run Time Package), the shared graphics,
music, and sound that RPG Maker installed on the player's PC. A game that ships
all of its own files doesn't need it. Without the RTP, a game that does need it
shows blank graphics, plays without music, or stops with an error about a missing
file.

The RTP isn't included with Leaf. Install the RPG Maker 2000 or 2003 RTP on a
Windows PC, then copy the folders it installs (`Backdrop`, `Battle`, `CharSet`,
`ChipSet`, `Music`, `Sound`, and the rest) into a folder named after its version
in `BIOS/rtp/`:

```text
BIOS/rtp/2000/CharSet/
BIOS/rtp/2000/Music/
...
BIOS/rtp/2003/CharSet/
BIOS/rtp/2003/Music/
...
```

EasyRPG works out which version a game was made with and looks in the matching
folder, so you can keep both. Games on a second SD card use that card's `BIOS/`
folder, so give that card its own copy.

## Arcade and Neo Geo

Arcade games are stricter about files than other systems:

- Pick the right folder: `Roms/ARCADE/` for the normal FinalBurn Neo arcade
  library, `Roms/NEOGEO/` for all Neo Geo sets, home (AES) and arcade (MVS)
  together, and `Roms/MAME/` only if you maintain a MAME 03+ set.
- Match the ROM-set version. A set built for a different version of the core
  fails to load without an error, even when the game name looks right.
- Keep sets zipped. Arcade games load from their `.zip` by exact filename, so
  don't unzip or rename them.
- Keep parents and BIOS. A clone needs its parent set beside it, and every Neo
  Geo game needs `neogeo.zip` in `BIOS/`.

Leaf shows arcade games under their real titles. See
[Arcade names](/guide/games/#arcade-names) to override one.

For the home-console (AES) version of a Neo Geo game, open the RetroArch in-game
menu while it's running, go to **Core Options**, and set **Neo-Geo mode** to
AES. A BIOS that contains the Universe BIOS also lets you pick console and
region at boot.

`.neo` files (the NeoSD / Darksoft flashcart format) aren't supported. FinalBurn
Neo needs the original zipped ROM sets.

## PICO-8

PICO-8 carts in `Roms/PICO8/` run in the bundled FAKE-08.
[Native PICO-8](/guide/pico-8/) is an optional integration that plays the same
carts in a PICO-8 runtime you buy separately.

## Standalone emulators from content paks

An emulator installed by a content pak can use **MENU** for its own menu. Tap
and release **MENU** to open it. If the pak has no menu, **MENU** shows **Return
to Leaf?** instead. Tap **MENU** again within four seconds to quit, or let the
prompt disappear to keep playing.

If a session is stuck, release the other controls, centre the stick, and hold
the handheld's **MENU** button alone for three seconds. Leaf asks the emulator
to quit. If it stays open, keep holding for another two seconds to force it to
stop. Unsaved progress can be lost, and nothing appears on screen
during the hold. Releasing **MENU**, or touching any other button, the D-pad,
the stick, **Volume** or **Power**, cancels it. Release **MENU** before you try
again.

**MENU** held with another button never opens the emulator's menu, and **MENU +
Volume** still changes brightness.

On an external controller, **Guide** goes straight to the emulator and can't do
the escape hold. If the pak has no menu, **Guide** shows **Return to Leaf?** and
a second press quits. If the emulator stays open, confirm again at least two
seconds later to force it to stop.
