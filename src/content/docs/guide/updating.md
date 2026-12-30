---
title: Updating
description: Update Leaf and xylem over Wi-Fi from the launcher or from a computer, and go back to an older Leaf.
---

Leaf and xylem, the system under it, both update from the launcher over Wi-Fi.
Leaf picks versions that belong together, so there is one update to install at a
time.

:::note[Coming from Leaf 0.14 or older?]
Leaf 0.14 gets no more updates, and its **System Update** can't take you to Leaf
1.0. It says the release **requires a newer updater**. Leaf 1.0 starts with a new
card, so follow
[Moving from Leaf 0.14](/guide/moving-from-0-14/) instead.
:::

## Before you start

- Connect to Wi-Fi. Open **Settings > Wi-Fi** and join a network.
- Charge the battery, or plug the device in.

## Update from the launcher

1. Press **MENU**, switch to the **Actions** tab (**L1 / R1**), and choose
   **System Update**.
2. Choose **Check Releases**. **Available** shows the new version.
3. Choose **Download**.
4. Choose **Install**, and confirm. The device restarts and installs the update.
   Leave it on: this takes a few minutes.

You land back in Leaf. **Menu > Info > Device** shows the versions you're running.

Your games, saves, states, settings and library stay as they are.

## Update channel (Stable or Beta)

At the top of the **System Update** page is **Update Channel**. Press
**Left / Right** (or **A**) to switch it.

- **Stable** (the default) offers the normal releases.
- **Beta** also offers tester builds. They arrive earlier, and they may be
  unstable. Back up anything you care about before you install one.

Switching to **Beta** asks you to confirm. Switching back to **Stable** is
immediate.

## Go back to an older Leaf

1. On the **System Update** page, open **Releases**.
2. Choose the version you want and confirm.
3. Choose **Download**, then **Install**.

Only versions that run on your xylem are listed. xylem itself isn't taken back.

## Update from a computer

This is also how you update a card from one of the xylem betas. On a Miniloong
Pocket 1, a card made with beta 1 or 1.1 can't use the `.xup` file. Instead,
[write the new xylem image over it](/guide/recovery/#write-xylem-again), which
keeps your games and saves, and then copy the Leaf ZIP.

1. Download `Leaf-<version>-xylem-mlp1.zip` or
   `Leaf-<version>-xylem-rgdsplus.zip` from the
   [latest release](https://github.com/Utility-Muffin-Research-Kitchen/Leaf/releases/latest).
   If the release notes ask for a newer xylem, download its `.xup` file for your
   device from
   [xylem's releases](https://github.com/Utility-Muffin-Research-Kitchen/xylem/releases/latest)
   too.
2. Copy the files to the top of the **LEAF** drive, not into a folder. Don't
   unzip anything.
3. Put the card back in the device and turn it on. It installs xylem first and
   then Leaf, and removes the files when it's done.

## Blocked: no space

An update needs room on the card that Leaf is on, for the download and for the
new version beside the old one. Delete or move something and try again. Nothing
has changed on your card yet.

## Blocked: battery low

Charge the device or plug it in, then choose **Install** again.

## The download fails

Check your connection in **Settings > Wi-Fi** and try again.

## xylem is still the old version after an update

When a new xylem doesn't start properly, the device goes back to the one before
it by itself, and the Leaf you had keeps running. That version isn't offered to
you again. Please tell us in the [Leaf Discord](https://discord.gg/q5F7cZ7KRp),
with a [report](/guide/recovery/#send-a-report).

## An update you expected isn't offered

Check **Update Channel** on the **System Update** page, and choose **Check
Releases** again.
