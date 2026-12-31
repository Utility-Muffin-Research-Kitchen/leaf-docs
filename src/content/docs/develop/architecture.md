---
title: How Leaf is built
description: How Leaf is put together - xylem under it, the launcher's components, and what each repository does.
---

Leaf is a launcher that runs on xylem, a small Linux of its own, from the SD card
of a Miniloong Pocket 1. This page covers how the two fit together, the launcher's
processes, and the repositories they live in.

![Leaf's architecture as a stack: the Leaf launcher (jawakad daemon spawning jawaka-launcher, jawaka-menu, jawaka-osd and jawaka-ledd, all built on Catastrophe) sits on leaf-xylem-session, which sits on xylem (Weston, the kernel and drivers, PulseAudio, Wi-Fi and Bluetooth, updates in two root slots) running on the Miniloong Pocket 1](/architecture.svg)

## xylem underneath

xylem is one Linux distribution for the Rockchip RK356x handhelds, built with
Buildroot. What every board shares is common, and each board has a folder for
what is its own. It brings a kernel from kernel.org with ROCKNIX's patches, Arm's
Mali driver for the GPU, Weston as the compositor, PulseAudio for sound, and the
Wi-Fi and Bluetooth stacks.

Everything is on the SD card, and nothing on the device itself is changed.

- **The card** holds a boot partition, two root slots for xylem, a small data
  partition for xylem's own settings (SSH keys, radio and display choices), and
  the games partition. That one is an exFAT drive named **LEAF** with Leaf, your
  games and your saves. The first start makes it from the rest of the card.
- **Starting Leaf.** xylem starts Weston, then runs Leaf's session from a fixed
  path on the LEAF drive, and starts it again if it ends. Before that, it
  installs a Leaf zip from the top of the drive when there is a newer one. The
  card image in Leaf's releases carries such a zip, and xylem copies it to the
  drive on the first start. With no Leaf and no zip, it shows a screen that says
  so.
- **Updates.** A new xylem is written to the root slot that isn't in use, and
  the card keeps starting the old one until the new one has started properly.
  Leaf's **System Update** only downloads the files to the LEAF drive and
  restarts; xylem installs them.
- **The boundary.** Leaf changes the system only through xylem's own commands:
  for the radios, the refresh rate, SSH, ADB and USB storage mode. The
  [xylem contract](https://github.com/Utility-Muffin-Research-Kitchen/leaf-contracts/blob/main/docs/xylem-os.md)
  writes down each of them, and the board file every image has.

## The launcher stack

xylem starts **`leaf-xylem-session`**. It sets Leaf's runtime environment, runs
the daemon and starts it again after a crash (three crashes within two minutes
stop it), and turns the device off or restarts it for the launcher once
everything has stopped.

The launcher itself is several cooperating processes:

- **`jawakad`** - the daemon. Owns the library, the launch lifecycle,
  sleep and wake, platform actions, performance profiles, and coordination with
  the in-game menu. It also reads the built-in controls and passes them on to
  games and apps as one virtual pad, the **Leaf Gamepad**, which is the same on
  every board.
- **`jawaka-launcher`** - the on-screen launcher UI.
- **`jawaka-menu`** - the main menu and the in-game menu.
- **`jawaka-osd`** - on-screen overlays (volume, brightness).
- **`jawaka-ledd`** - the RGB ring around the stick.

The daemon is the normal entry point and spawns the UI binaries. The daemon and
the UI talk over a local IPC socket, used for things like performance changes
and in-game menu actions. Small command-line tools on the same socket, such as
`jawaka-platformctl` and `jawaka-retroarchctl`, let apps and scripts ask the
daemon for things.

## Catastrophe (the UI toolkit)

The launcher and Leaf-native apps are built on Catastrophe, a small C UI toolkit.
The launcher exports its appearance (colors, list/pill style, fonts, hint
visibility) to apps through environment variables, so an app built on Catastrophe
takes on the launcher's look.

## Platform and graphics

Device-specific behavior (display, audio, Wi-Fi, Bluetooth, LED, performance, and
storage) sits behind a platform layer, with a table for each board, so most of
the launcher doesn't know which device it runs on. A new board is added to the
same tables.

Weston composites everything with its kiosk shell, and Leaf renders with OpenGL
ES through the Mali driver.

## Games

RetroArch and its libretro cores run most systems. Standalone emulators run the
rest: DSperate and Fun DraStic for Nintendo DS, PPSSPP for PSP, and Mupen64Plus,
Flycast and YabaSanshiro as alternates. Leaf's zip carries all of them. Pak Rat, the on-device store, adds more systems, apps and themes.

## Repositories

Leaf is split across several repositories in the
[Utility-Muffin-Research-Kitchen](https://github.com/Utility-Muffin-Research-Kitchen)
organization, and two in Helaas's account, which the table links to. Each is an
independent repo with its own build.

| Repo | Role |
|---|---|
| **Leaf** | Release zips and update files, and the cross-repo build. It calls each repo's own build and package targets, assembles the card's payload, and stages it to a device over SSH |
| **leaf-sources** | Source archives for each Leaf release: the game recorder, and the emulators whose licence asks for them |
| **xylem** | The operating system under Leaf: a Buildroot tree for the RK356x handhelds, with its card images and update files |
| **xylem-toolchain** | The Docker image Leaf and its apps are cross-compiled with, built from xylem's own toolchain |
| **Jawaka** | The launcher stack - `jawakad` daemon + launcher + menu + OSD. Depends on Catastrophe |
| **Catastrophe** | Shared header-only C UI toolkit the launcher and apps are built on |
| **leaf-contracts** | Public schemas, fixtures, and normative contracts, including what xylem gives Leaf and the content-pak interface for third parties |
| **retroarch-builds** | RetroArch fetch/build/packaging, with its shader bundle and menu assets |
| **Cores-spruce** | libretro core builder, forked from [spruceOS](https://github.com/spruceUI)'s build lane (downstream of [libretro-super](https://github.com/libretro/libretro-super)) |
| **leaf-n64-standalone** | Standalone Mupen64Plus, a second Nintendo 64 emulator |
| **DSperate-pak** | DSperate, Leaf's default Nintendo DS emulator |
| **Fun-Drastic-standalone** | Fun DraStic by tenlevels, a second Nintendo DS emulator; its source is mirrored in **Fun-Drastic-src** |
| **PPSSPP-spruce** | PPSSPP for PSP |
| **[Flycastrophe](https://github.com/Helaas/Flycastrophe)** | The Flycastrophe core, Leaf's default for Dreamcast, Atomiswave and Naomi |
| **Flycast-standalone** | Standalone Flycast for Dreamcast, Atomiswave and Naomi |
| **Yabasanshiro-standalone** | Standalone YabaSanshiro for Saturn |
| **Yabadabadoo-pak** | The Yabadabadoo Saturn core, Leaf's default for Saturn |
| **leaf-recorder** | The game recorder that [Recording](/guide/recording/) uses |
| **CentralScrutinizer** | Network file/ROM manager - a web UI served from the device (a bundled app) |
| **Thing-File** | The File Explorer app (a `.pak`) |
| **Fugazi** | The Fugazi live CRT-shader tuner app (a `.pak`) |
| **joes-calibrage** | Joe's Calibrage, the analog-stick calibration app (a `.pak`) |
| **PortMaster-xylem** | PortMaster for Leaf, installed from Pak Rat |
| **DiscoBoy** | The Disco Boy music player, installed from Pak Rat |
| **VideoFromHell** | The Video From Hell video player, installed from Pak Rat |
| **[SDLReader-brick](https://github.com/Helaas/SDLReader-brick)** | The SDLReader document reader, installed from Pak Rat |
| **Nimbus** | The Nimbus weather app, installed from Pak Rat |
| **Leaf-Itchio-Pak** | The Itch.io client, installed from Pak Rat |
| **Leaf-Syncthing-Pak** | Syncthing, installed from Pak Rat |
| **Leaf-RAOfflineProxy-Pak** | The offline RetroAchievements proxy, installed from Pak Rat |
| **PICO-8-pak** | Native PICO-8 and Splore with the runtime you buy, installed from Pak Rat |
| **ScummVM-pak** | Buildable reference content pak: adds the ScummVM system, its libretro core, and the standalone ScummVM. The clean-checkout example to clone and validate against leaf-contracts |
| **J2ME-pak** | Content pak: adds the J2ME system for Java phone games, the FreeJ2ME-Plus libretro core, and the Java runtime it needs |
| **leaf-themes** | Community themes and the submission flow that publishes them to Pak Rat |
| **leaf-docs** | This documentation site |

Leaf 0.14, for the Miniloong Pocket 1's stock firmware, is built from Leaf's
`release/0.14` branch. It also uses **mlp1-toolchain**,
**miniloong-launcher-switcher**, **miniloong-adb-keeper**, **ssh-server** and
**PortMaster-mlp1**, which Leaf 1.x doesn't.
