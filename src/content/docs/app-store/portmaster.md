---
title: PortMaster
description: 'Browse, install, and run compatible native game ports with PortMaster on Leaf.'
---

Use PortMaster to browse, install, and run compatible native game ports on
Leaf. If a port needs game data you provide, PortMaster shows what you need
before you install it.

:::caution[Unofficial PortMaster integration]
Leaf's PortMaster integration is unofficial and is not supported by the
PortMaster project. Please do not ask for help with Leaf or the Miniloong Pocket
1 in the official PortMaster Discord. For installation, compatibility, or game
problems on Leaf, [open a Leaf GitHub issue](https://github.com/Utility-Muffin-Research-Kitchen/Leaf/issues)
or ask in the [Leaf Discord](https://discord.gg/q5F7cZ7KRp).
:::

## Install

Install **PortMaster** from Pak Rat; see
[installing an app](/app-store/introduction/#installing-an-app). It appears in
the **Apps** tab.

## On Leaf's own OS (xylem)

Select **PortMaster** in **Apps** and press **A** to open it directly. You
don't need a separate setup or runtime downloads. Python, 32-bit ARM support,
and `box86` are built in.

Select **PortMaster** in **Apps** and press **X** (**Settings**) to open
**PortMaster Settings**. You can:

- Switch the face-button layout. **Nintendo** follows the button labels, and
  **Xbox** follows the button positions.
- Choose which SD card to install new ports on or move installed ports between
  cards.
- Update or reset the PortMaster app.
- Sync artwork or repair ports you've copied by hand.

To install ports yourself, copy the `.zip` or `.squashfs` packages into
`Roms/PORTS/autoinstall/`. They install automatically the next time you open
PortMaster.

## On stock firmware

### Setting it up

Open **PortMaster** from the **Apps** tab, then choose **Install PortMaster**.
The manager downloads the upstream app and Leaf's compatibility files. When it
finishes, choose **Launch PortMaster** to browse the available ports and follow
the instructions for each one.

### Using two SD cards

If you run a [second SD card](/guide/games/#a-second-sd-card), the manager can
work across both.

- **Default Install Card** - choose which card new ports install to. Ports are
  large, so this is the setting to change when the boot card is filling up.
- **Manage Ports** - see what's installed on each card and move a package from
  one to the other. A move is verified with checksums, and if it's interrupted
  the manager picks it back up: the menu shows a pending-recovery count until
  it's finished.

Not every package can move. Ones that share files with another installed port,
or that the manager can't relocate safely, are marked as such and it tells you
why rather than attempting it.

### Adding ports yourself

Some ports aren't in PortMaster's list, such as a test build or a port shared by
its author. You can add those from a ZIP or from a folder.

Ports from outside PortMaster's list are supported by their authors, may need
game data you own, and aren't guaranteed to work on Leaf.

#### From a ZIP

1. Open **PortMaster** from the **Apps** tab and choose **Launch PortMaster**.
   The first time, it creates an `autoinstall` folder in `Roms/PORTS/` with a
   short `README.txt`.
2. Copy the port's ZIP into `Roms/PORTS/autoinstall/` as it is, without
   extracting it.
3. Launch PortMaster again. It installs each ZIP in the folder and applies
   Leaf's compatibility changes, the same as for a port from its list.

A ZIP that installs is removed from the folder. One that fails stays there, so
you can try again. With two SD cards, use the folder on the card chosen under
**Default Install Card**.

Don't put `PortMaster.zip` in this folder. PortMaster skips it, because Leaf
handles PortMaster's own updates (see [Updates and repairs](#updates-and-repairs)).

#### From a folder

If the port is already extracted, copy its `.sh` launch script and its folder
side by side into `Roms/PORTS/`, then launch it from **Ports** like any other
game. The first launch takes a few seconds longer while Leaf adapts the port to
the Miniloong Pocket 1. Later launches start straight away.

### Updates and repairs

Open the PortMaster manager from the **Apps** tab to check for a compatible
update. Choose **Repair PortMaster** if the app or its compatibility files are
missing or damaged, or if **Launch PortMaster** shows **Setup needed** after you
update the manager from Pak Rat. The repair checks the installed files, restores
what Leaf needs to launch PortMaster, and scans your installed ports again so
they get the update's fixes.
