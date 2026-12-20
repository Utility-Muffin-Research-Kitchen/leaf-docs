---
title: Building from source
description: Build Leaf from public source, stage it to your handheld over SSH, and make the install zips.
---

You can build Leaf from public source on a macOS arm64 host with Docker. You
don't need ScreenScraper credentials or the private `umrk-workspace` repo for a
development build.

## Set up

Install Docker and make sure it is running. Clone Leaf into a parent directory,
then run these commands from the `Leaf` checkout:

```sh
make bootstrap
docker pull ghcr.io/utility-muffin-research-kitchen/xylem-toolchain:main
docker tag ghcr.io/utility-muffin-research-kitchen/xylem-toolchain:main \
  ghcr.io/utility-muffin-research-kitchen/xylem-toolchain:local
make doctor
```

`make bootstrap` clones the public sibling repos that Leaf builds from.
`make doctor` checks Docker, `python3`, `ssh`, `zip` and the toolchain image,
and whether it can reach your handhelds.

RetroArch, the cores, the standalone emulators and the bundled apps are built in
their own repos, and Leaf takes their build output. Build the ones you need
there first; each repo's README has the command. The
[repository table](/develop/architecture/#repositories) shows which repo owns
what.

ScreenScraper is disabled in a development build unless you provide your own
developer credentials. To enable it, copy `Jawaka/.env.example` to the ignored
`Jawaka/.env.local` and set `SCREENSCRAPER_DEV_ID` and
`SCREENSCRAPER_DEV_PASSWORD`, or export both variables in your environment.

## Stage to your handheld

Leaf copies a build to a handheld running Leaf 1.x over SSH. Connect it with a
USB cable, then run one of these from `Leaf`:

```sh
make xylem-stage                            # Miniloong Pocket 1, at 10.61.0.1
make xylem-stage XYLEM_PLATFORM=rgdsplus    # RG DS Plus, at 10.60.0.1
```

Set `LEAF_XYLEM_SSH_KEY` to the SSH key your handheld accepts, and `XYLEM_HOST`
to reach it at another address, such as over Wi-Fi. Leaf builds the launcher,
checks that the handheld is the one you named, and won't stage while a game is
running. It restarts Leaf when it's done. Your library, settings and saves stay
as they are.

Add more with `XYLEM_STAGE_FLAGS`, for example
`make xylem-stage XYLEM_STAGE_FLAGS="--games --cores all"`:

- `--games` stages RetroArch, its shaders, PPSSPP and two cores. Add
  `--cores all` for every core.
- `--emulators all` stages the standalone emulators. To stage only some, name
  them: `--emulators "flycast dsperate"`.
- `--bundled` stages the four apps that come with Leaf.
- `--pak DIR` stages one app you built, such as
  `--pak ../Thing-File/build/mlp1/package/Thing-File.pak`.

## Build the install zips

```sh
toolchain_image="$(docker image inspect --format '{{.Id}}' \
  ghcr.io/utility-muffin-research-kitchen/xylem-toolchain:local)"
make xylem-zip XYLEM_PLATFORM=mlp1 LEAF_RELEASE_VERSION=1.0.0 \
  TOOLCHAIN_IMAGE="$toolchain_image"
make xylem-zip XYLEM_PLATFORM=rgdsplus LEAF_RELEASE_VERSION=1.0.0 \
  TOOLCHAIN_IMAGE="$toolchain_image"
make xylem-update-json LEAF_RELEASE_VERSION=1.0.0
```

The full `sha256:` image ID keeps the toolchain fixed throughout the build.
Build one board at a time: both write the same `SHA256SUMS`. The zips,
`SHA256SUMS` and the update files are written under `Leaf/build/release/xylem/`.
Leaf checks each zip before it writes it, and stops with a message when
something is missing, such as an emulator's files or the shaders for a system.

## Run the tests

```sh
make policy-tests          # quick checks, no Docker
make xylem-session-test    # the session, staging and zip tests, in Docker
```

`make xylem-session-test` needs the `Jawaka` checkout beside `Leaf`.
