<div align="center">

<img src="launcher/icon.png" alt="BIONICLE emblem" width="128">

# BIONICLE (GameCube, Europe)

Support for the **European disc (`GVOP69`)** in the native port of *BIONICLE* by the Nimbus Recomp Project

</div>

## Based on Nimbus's port

This is a modified version of **[Bionicle-GC-Recomp](https://github.com/thebabyhippo303/Bionicle-GC-Recomp)** by
**[thebabyhippo303 and the Nimbus Recomp Project](https://nimbusrecomp.org)**. They made the port, its launchers and every tool it stands on:

- [Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter), which translates the game's PowerPC code to C
- [Kami-No-Shinden](https://github.com/thebabyhippo303/Kami-No-Shinden), the GameCube host
- [Eye of Providence](https://github.com/thebabyhippo303/eye-of-providence), the Vulkan renderer

Their port runs the USA disc (`GVOE69`). If that is the disc you have, use theirs. This one isn't made or endorsed by
them, so please report its problems here and not to them.

## What this version changes (since 2026-12-30)

- Accepts the European disc, which has English, French, German, Spanish, Italian and Danish according to GameTDB.
- `patches/host-pal.patch` adds to the host: 50 Hz PAL video timing (used only when the game asks for it), the PAL video
  mode the console leaves in memory for a European disc, the picture of interlaced PAL modes, movies centred in them, and the console's language setting (`--language es`).
- The Android app passes the phone's language to the game.
- The Android app prepares its shaders while it loads, with the list from Nimbus's own release and
  the ones only the European game uses (`patches/shaders-europe.json`), so play doesn't stutter.
- On Qualcomm GPUs the Android app sends the draw settings again after each pipeline change (`launcher/android/vk_state.cpp`).
  Without this an AYN Thor left out parts of the picture, such as the ring of the pause menu and pieces of Tahu's armour.
- Its own Android package name, so it installs beside the original.

## Status

**In progress.** On Android (AYN Thor) it starts, shows its menus and subtitles in Spanish and plays at 50 fps. Saving
and loading work. Only the first level was tried so far, and nobody has checked the sound by ear, though there is some. Linux and Windows are untested.

## Building

See [`docs/BUILDING.md`](docs/BUILDING.md). Use `--as-released`: the patch is made for the host version in `versions.json`.

## No game data

There is no game code or art in this repository. You need your own copy of the European disc.

## License

**GPL-3.0-only** (`LICENSE`), the same as the original. Third-party parts are in [`PROVENANCE.md`](PROVENANCE.md), with their
licenses in `LICENSES/`. BIONICLE belongs to its owners.
