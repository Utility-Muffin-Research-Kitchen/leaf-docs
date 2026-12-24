---
title: Contributing
description: How to contribute to Leaf - where to start and the project's conventions.
---

Contributions are welcome. Leaf is cooked up in the open at the
[Utility-Muffin-Research-Kitchen](https://github.com/Utility-Muffin-Research-Kitchen).

## Where to start

1. Find the right repository for your change in the
   [repository table](/develop/architecture/#repositories). Keep changes in the
   owning repo: launcher logic in Jawaka, UI-toolkit changes in Catastrophe, the
   operating system, its boot and its updates in xylem.
2. Read that repo's README and any plans or docs it carries.
3. See [Building from source](/develop/building/) to get a build going and onto
   your device.

## House conventions

- Write C. Reach for C++ only when it materially simplifies a subsystem.
- Catastrophe names are `cat_` (public), `cat__` (internal), and `CAT_`
  (macros, constants, enums). Jawaka uses `jw_` and `jw__`. Use descriptive
  variable names: `screen_w`, not `sw`.
- Spawn processes with `fork`/`exec`. Don't call `system()`.
- Keep what goes on the LEAF drive safe on exFAT and FAT: no symlinks, no
  reliance on execute bits, no desktop-only filesystem assumptions in shared
  launcher or runtime behavior.
- Use the runtime path contract. Don't hardcode SD, launcher, app, or data roots;
  use the shared environment variables.
- Change the system only through xylem's own commands, as the
  [xylem contract](https://github.com/Utility-Muffin-Research-Kitchen/leaf-contracts/blob/main/docs/xylem-os.md)
  lists them. Don't load modules, start daemons or write xylem's partitions from
  Leaf or an app.
- Keep code device-agnostic: what differs between boards goes in that board's
  table, so the same code runs on the Miniloong Pocket 1 and the RG DS Plus.

## Pull requests

- Keep changes scoped to one concern and one repo where possible.
- Build the affected component, and try it on a device when it changes what
  runs there.
- Open the PR against the owning repo. A maintainer reviews and merges. Changes
  to xylem and leaf-contracts are reviewed by both maintainers.
