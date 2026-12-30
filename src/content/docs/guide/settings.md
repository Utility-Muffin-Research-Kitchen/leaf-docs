---
title: Settings reference
description: A reference for the Leaf launcher's Settings menu, grouped by section.
---

A reference for the Settings menu. Press the **MENU** button to open the **System**
page. It opens on the **Settings** tab, whose sections are listed below. The other two
tabs, **Actions** and **Info**, are covered under
[The System page](#the-system-page-menu-button) at the end.

![The Settings tab of the System page, listing the sections: Appearance, Home Screen, Display & Sound, Lighting, Wi-Fi, Bluetooth, Games, Hotkeys & Rumble, and System](/settings-home.png)

## Appearance

![Leaf's sixteen color schemes - seven dark and seven light, paired by spectrum color, and the grayscale pair Ebony and Birch](/theme-swatches.png)

- **Color Scheme** - seven dark schemes, seven light ones, and two monochrome
  schemes (**Ebony** and **Birch**). **Leaf**, a soft green, is the default.
- **Colors** - change individual colors (accent, background, text, selection, hints,
  button label, button background) with a color picker. Editing any color switches
  the scheme to "Custom."
- **Theme** - a theme from the `Themes` folder on the SD card, or **None**. A theme
  restyles Grid view and Cover Flow with its own wallpaper, colors, and system art.
  See [Themes](/guide/pak-rat-themes/).
- **Font** - the font family, Nunito by default, with eight more to choose from.
  Some languages swap in another font or lock this row. See
  [Language](/guide/language/#what-changes).
- **Font Size** - Small, Default, Large, or Extra Large.
- **List Style** - Rounded, Soft, Square, or the directional Leaf pill.
- **Round Cover Art** - off by default, so box art in your game lists, **Recents**,
  **Favorites**, and search has square corners. Turn it on to round the art to match
  **List Style**. System icons stay square, and Grid tiles keep their own corners.
- **Status Bar** - toggle the **Button Hints** footer and each status indicator:
  **Clock** (with style options), **Battery**, **Wi-Fi**, **Bluetooth**, and
  **Volume**. With Button Hints off, content expands to fill the screen.

## Home Screen

- **Home Layout** - **Tabs** (the default list-and-tabs view), **Coverflow** (a
  box-art carousel with console icons; press **X** on a game for search and its
  Options), or **Grid** (a page of tiles).
- **Grid Size** - how many tiles Grid view fits on a page: **2 x 2**, **3 x 2**,
  **4 x 3**, **5 x 3**, **5 x 4**, **6 x 4**, **6 x 5**, or **8 x 6**.
  **Automatic** follows the active theme's suggestion, or **4 x 3** when it makes
  none. The row reads a dash while Home Layout isn't **Grid**.
- **System Icons** - which built-in system artwork Leaf draws: **Automatic**,
  **Flat**, or **Photographic**. A theme's own icons win where it has them.
- **Tab Switching** - Glide for a sliding page transition, or Snap for an instant
  cut.
- **Startup Tab** - which tab the launcher opens on: Recents, Favorites, Games, or
  Apps. Only tabs you have left visible are offered.
- **Home Tabs** - hide the tabs you don't use and reorder the rest. **A** switches a
  tab off or on in place, and **X** grabs a row so Up/Down moves it. At least one
  tab always stays visible.

## Display & Sound

![The Display & Sound settings page: a Brightness slider, a Color Temperature slider on Neutral, Refresh Rate set to 100 Hz, Black Frame Insertion reading "On (50 fps)", a Volume slider, Audio Output on Speaker, a Test Sound row, and HDMI Output on TV](/settings-display.png)

- **Brightness** - screen backlight level.
- **Color Temperature** - makes the screen warmer or cooler, from **4000 K**,
  the warmest, to **10000 K**, the coolest. Left warms it and right cools it.
  **Neutral** (6500 K) leaves the colors as they are. It changes everything on
  the screen, games included, and stays set through sleep and restarts. On an
  RG DS Plus it changes the top screen only. [Screenshots](/guide/screenshots/)
  don't show it.
- **Refresh Rate** - **60**, **100**, or **120 Hz** on devices whose screen
  supports changing it, or **Unavailable** otherwise. **60** and **120** suit
  60fps (NTSC) games, and **100** suits 50fps (PAL) games: 100 divides evenly by
  50, so every frame stays on screen for the same time and scrolling doesn't
  stutter the way it does at 60. 120 shows less motion blur than 60, and 60 uses
  the least power. With **Game Performance** on **Auto**, every game gets the
  Performance profile at 100 or 120 Hz. If a demanding game runs at full speed
  at 60 Hz but slows down at 120, play it at 60. The panel only advertises
  60 Hz; [Measuring the refresh rate](/panel-refresh-measurement/) shows how the
  higher rates were confirmed.
- **Black Frame Insertion** - inserts a black frame between game frames to cut
  motion blur in fast-scrolling games. It needs **120 Hz** for 60fps games and
  **100 Hz** for 50fps (PAL) games. At 60 Hz the row is grayed out as "100/120 Hz
  only", and on devices without refresh-rate switching it reads **Unavailable**.
  The row names the frame rate it's set up for, such as "On (50 fps)". It's one
  setting for every game, so match it to what you're playing: a 60fps game left
  at 100 Hz runs slow. It applies to RetroArch games and dims the picture, so
  turn Brightness up. If you see flicker at 100 Hz, turn it off.
- **Audio Output** - where the sound goes: **Speaker**, **Headphones** in the jack,
  a connected **Bluetooth** device, a **TV**, or **USB-C** for USB-C headphones and
  USB sound cards. Use the left and right buttons to switch. When you plug
  something in, the sound moves to it by itself. On a Miniloong Pocket 1, plug USB-C
  headphones into the top USB-C port. That's also the port for a computer, so
  unplug them before you copy games over USB or use ADB with a cable. On an RG DS
  Plus, use the port marked OTG.
- **Volume** - system volume. The hardware volume keys change it too and show an
  on-screen overlay. A TV has a volume of its own.
- **Test Sound** - plays a short clip on the current output.
- **Use Both Screens** - RG DS Plus only. Off by default. Turns on the second
  screen in the launcher to show the selected game, system, or app, or status
  and button hints. Changing this setting restarts the display.
- **HDMI Output** - Miniloong Pocket 1 only. What happens with
  [a TV on the HDMI port](#a-tv-on-the-hdmi-port).

### A TV on the HDMI port

Connect a TV or monitor to the HDMI port of the Miniloong Pocket 1, and the
picture and the sound move to it. That works in the launcher and in the middle of
a game. When you pull the cable, both come back. **HDMI Output** sets what you see
while a TV is connected:

- **TV** - the picture is on the TV and the device's own screen is off. This is the
  default.
- **TV and Screen** - the picture is on both.
- **Off** - Leaf doesn't use the port.

The picture keeps its shape, with black at both sides of a wide TV. The sound goes
to headphones when some are connected, by wire or Bluetooth, and to the TV
otherwise.

A TV runs at 60 Hz, so **Refresh Rate** doesn't apply to it and **Black Frame
Insertion** reads **Not on a TV**. If a game was already running at 100 or 120 Hz
when you connected the TV, it can run slowly there. Quit the game and start it
again.

## Lighting

Miniloong Pocket 1 only.

![The Lighting settings page: Enable on, Mode set to Breath, a green Color swatch, Brightness 5, and Speed 5](/settings-lighting.png)

Control the RGB ring around the stick:

- **Mode** - solid, breathing, and rainbow, plus a few animated effects, and
  [Battery Level](#battery-level), which shows how much charge is left.
- **Color**, **Brightness**, and **Speed**.

The default is a breathing green glow. Clicking the stick turns the ring on or off.

### Battery Level

![The Lighting settings page with Mode set to Battery Level: Color reads Automatic and Speed reads Fixed, while Brightness can still be changed](/settings-lighting-battery.png)

With **Mode** set to **Battery Level**, the ring's color follows the battery, in
games as well as in the launcher:

- **Blue** - 81 to 100%
- **Green** - 61 to 80%
- **Orange** - 41 to 60%
- **Red** - 21 to 40%
- **Flashing red** - 20% and below

The ring changes within about 5 seconds of the charge moving into a new band, and
straight away when the device wakes from sleep. Charging uses the same colors. If
the battery can't be read, the ring stays dark until it can.

In this mode **Color** reads **Automatic** and **Speed** reads **Fixed**.
**Brightness** still works, and 0 keeps the ring dark, flash included. Your chosen
color comes back when you switch to any other mode.

Low-battery warnings and shutdown work the same in every mode.

## Wi-Fi

Scan for and join networks, see connection status, signal strength, and IP
address, and turn the radio on or off. The on/off state persists across reboots.

## Bluetooth

Pair and connect headsets and controllers. Press **X** to scan, then connect or pair
the device you want. Leaf doesn't scan in the background. For controllers, see
[Controllers](/guide/controllers/).

- One audio device connects at a time. A game controller can stay connected
  alongside a headset.
- Game and system audio follows the connected headset. You can still pick the output
  under **Display & Sound > Audio Output**.
- Reconnect a paired device from this page whenever you want it. **Y** unpairs it.

## Games

Artwork comes from ScreenScraper.fr. Sign in first under [Accounts](#accounts).

- **Scrape Artwork** - start a scrape for **All Systems** or a single system. Each
  row shows how many of that system's games are missing art. **Y** switches between
  **Missing** (only games without art) and **Replace All** (re-fetch everything);
  **A** starts the scrape and drops you on the Scrape Queue to watch it. For one
  game, press **X** on it in the launcher instead. See
  [Adding games > Box art](/guide/games/#box-art).
- **Scrape Queue** - the live list of scrape jobs and their progress. **A** opens a
  finished job's result, **Y** filters the list, and **X** stops everything or
  clears finished rows.
- **Artwork Priority** - the order Leaf prefers artwork types (box art, title
  screen, in-game shot, and so on). It saves the first type a game has available.
- **Region Priority** - the order Leaf prefers regions when a game has art for
  several. On each list, **A** includes or excludes an entry, and **X** grabs an
  entry so Up/Down reorders it.
- **Game Performance** - how hard the device works during gameplay: **Auto**,
  **Balanced**, **Performance**, or **Battery Saver**. See
  [Playing games](/guide/playing/#per-game-performance).
- **Save Before Power Off** - off by default. When it's on and you hold the power
  button to shut down during a RetroArch game, Leaf asks you to release the button,
  saves the game to its quick-save slot, and then powers off. The save only starts
  after you let go. Resume from Recents or the Game Switcher, or at startup with
  **Resume Game on Boot**. Standalone emulators and apps don't save.
- **Resume Game on Boot** - off by default, and needs **Save Before Power Off**. The
  next time you turn the device on after one of those saves, Leaf opens the game
  where you left off. Hold **B** while Leaf starts to go to the launcher instead; the
  save stays where it is. If the save can't be loaded (the game's core changed, its
  SD card is missing, or RetroAchievements hardcore mode refuses it), Leaf opens the
  launcher with a notice, and you can try again from Recents or the Game Switcher.
- **Reset RetroArch Config** - restore RetroArch to its defaults. This erases
  settings stored in the shared config, but leaves per-core options, input remaps,
  games, and saves untouched. See
  [RetroArch settings](/guide/retroarch-settings/).
- **Accounts** - opens the sign-ins below.
- **Show Folders** - off by default. Turn it on to see a system's ROM subfolders as
  folders you open with **A**, instead of one list of every game. See
  [Folders in your lists](/guide/games/#folders-in-your-lists).
- **Hidden Games** - every game you hid with **Hide Game**, by name, with its card
  and path. Press **A** to unhide the selected game. A game whose file is no longer
  on the card reads **Not in your library**, and unhiding it clears it from the
  list. To delete a hidden game, unhide it, then choose **Delete Game** from its
  **Options**. See [Hiding a game](/guide/games/#hiding-a-game).

### Accounts

Press **A** on a row to enter your credentials with the on-screen keyboard, and
**Y** to sign out.

- **RetroAchievements** - signs RetroArch, Flycast, PPSSPP, and DSperate into
  retroachievements.org at every game launch, so achievements appear in
  supported games. Use your account username, not your email address.
- **ScreenScraper.fr** - signs Leaf into screenscraper.fr so it can download
  artwork. The row reads "Saved" until the first scrape verifies the login, then
  "Signed in as &lt;user&gt;" with your thread allowance and daily quota.

## Hotkeys & Rumble

- **UI Rumble** - the short buzz the interface makes as you move around it.
- **Game Rumble** - rumble inside games, handed to the emulator.
- **Strength** - how strong both are, from 0 to 100 percent in steps of 5. See
  [Rumble](/guide/rumble/).
- **Hotkeys** - the **MENU** button chords: the game switcher,
  [screenshots](/guide/screenshots/), and [recording](/guide/recording/), with the
  button each one answers to. See [Hotkeys](/guide/playing/#hotkeys).

## System

- **Language** - the language Leaf draws itself in. See
  [Language](/guide/language/).
- **Time Zone** - set your local time zone so the clock is correct.
- **Auto Sleep** - idle timeout before the device sleeps, or **Never**.
- **Force Off Hold** - how long you hold the power button before the hardware
  cuts power regardless of what is running: **6**, **8**, **10**, or **12 sec**,
  10 by default. A normal power off is still a 2 second hold. A longer hold gives
  Leaf more time to finish writing to the SD card.
- **SD Cards** - lists both cards, and offers to check, repair, or safely unmount
  one. Repair needs the charger connected and no game running. See
  [My SD card is read-only](/guide/sd-card-read-only/).
- **ADB over USB** - off by default. Turns on ADB over the USB cable; it doesn't
  work over Wi-Fi. It has no password, so anyone who connects the device to their
  computer has full control of it: turn it off before plugging into a computer or
  charger you don't trust. On Windows, nothing needs to be installed except `adb`.
- **Services** - background helpers an app installed, with what each one is doing
  and whether it starts with Leaf. The row appears only when something is
  installed.

## SSH

SSH is part of xylem. It is off by default and uses keys only, with no password.

1. Copy your public key as a file named `authorized_keys` to the top of the
   **LEAF** drive.
2. Restart the device. The file is read once and then removed.
3. Connect over Wi-Fi with `ssh root@<address>` (the address is on
   **Settings > Wi-Fi** and **Menu > Info > Device**), or over a USB cable with
   `ssh root@10.61.0.1` on the Miniloong Pocket 1 or `ssh root@10.60.0.1` on the
   RG DS Plus.

To change SSH or network settings from a computer, create `xylem-setup.txt` at
the top of **LEAF** with one setting per line:

- `hostname=NAME` - set the device's hostname
- `ssh=on` or `ssh=off` - turn SSH on or off
- `cable=NN` (`63` to `99`) - set the USB cable address to `10.NN.0.1`, useful
  when two devices are connected to one computer

The file is read once at the next start and then removed. `xylem.log` on
**LEAF** records what was done. **Menu > Info > Device** shows whether SSH is
on.

## The System page (MENU button)

Press the **MENU** button anywhere in the launcher to open the System page, and press
it again to go back to where you were. **B** steps back within System but doesn't
leave it. **L1 / R1** switch between its three tabs:

![The System page on its Actions tab, with Settings, Actions, and Info tabs across the top, a list of actions like Search, Pak Rat, System Update, and Rescan Library, and a live count of games, systems, and apps](/screenshot-system-menu.png)

- **Settings** - everything above. This tab opens first.
- **Actions**:
  - **Search** - search your whole library.
  - **Pak Rat** - the on-device store. See [App store](/app-store/introduction/).
  - **System Update** - check for, download, and install updates over Wi-Fi. See
    [Updating](/guide/updating/).
  - **Rescan Library** - re-index games and apps. The game and app counts show
    beside the row.
  - **Start 5-Game Mode** - launch the lockable five-game screen. See
    [5-Game Mode](/guide/five-game-mode/).
  - **Connect to a computer** - restart the device as a USB drive so you can
    copy games to **LEAF** and a second SD card. See
    [Copy games over USB](/guide/games/#copy-games-over-usb).
  - **Sleep**, **Reboot**, and **Power Off**.
- **Info** - read-only pages about your device and library:
  - **Device** - the installed Leaf version, system info (OS, kernel, hardware,
    SSH status, and USB cable and Wi-Fi addresses), and the open-source
    components Leaf is built on, each with its license. The full license text
    for every bundled emulator is also on the card under `licenses/`.
  - **Library** - total games, systems, and apps, favorites, box-art coverage, and a
    per-system breakdown.
  - **Playtime** - total time, games played, your most-played titles, and a
    per-system breakdown.
