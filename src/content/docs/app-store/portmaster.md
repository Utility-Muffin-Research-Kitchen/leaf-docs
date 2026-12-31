---
title: PortMaster
description: 'Browse, install, and run compatible native game ports with PortMaster on Leaf.'
---

Use PortMaster to browse, install, and run compatible native game ports on
Leaf. If a port needs game data you provide, PortMaster shows what you need
before you install it.

:::caution[Unofficial PortMaster integration]
Leaf's PortMaster integration is unofficial and is not supported by the
PortMaster project. Please do not ask for help with Leaf in the official
PortMaster Discord. For installation, compatibility, or game problems on Leaf,
[open a Leaf GitHub issue](https://github.com/Utility-Muffin-Research-Kitchen/Leaf/issues)
or ask in the [Leaf Discord](https://discord.gg/q5F7cZ7KRp).
:::

## Install

Install **PortMaster** from Pak Rat; see
[installing an app](/app-store/introduction/#installing-an-app). It appears in
the **Apps** tab.

## Opening PortMaster

Select **PortMaster** in **Apps** and press **A** to open it directly. There's no
separate setup: Python, 32-bit ARM support, and `box86` are built in. Some ports
need a runtime, such as Godot or Mono, which PortMaster downloads when you install
the port.

## PortMaster Settings

Select **PortMaster** in **Apps** and press **X** (**Settings**) to open
**PortMaster Settings**. You can:

- Switch the face-button layout. **Nintendo** follows the button labels, and
  **Xbox** follows the button positions.
- Choose which SD card to install new ports on or move installed ports between
  cards.
- Update or reset the PortMaster app.
- Sync artwork or repair ports you've copied by hand.

## Adding ports yourself

To install ports yourself, copy the `.zip` or `.squashfs` packages into
`Roms/PORTS/autoinstall/`. They install automatically the next time you open
PortMaster. With two SD cards, use the card set as **Default Install Card** in
**PortMaster Settings**: PortMaster doesn't look in the folder on the other one.

If you copy a port that's already unpacked, put its `.sh` file and its game folder
side by side in `Roms/PORTS/`. If it doesn't show up, choose **Repair Manual Port
Drops** in **PortMaster Settings**.
