<div align="center">

<img src="launcher/icon.png" alt="BIONICLE emblem" width="128">

# BIONICLE (GameCube, Europe)

Support for the **European disc (`GVOP69`)** in the native port of *BIONICLE* by the Nimbus Recomp Project

[![Available on Recompa](https://recompa.app/badge-en.svg)](https://recompa.app/port/bionicle-gc-recomp/)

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
- The Android app reads the disc you choose through the access Android gives it for that one file. Until 0.1.1 it opened the
  file again by its path, and Android can refuse that ("The file can't be opened.") to an app without access to all files.
- The first controller you use is player 1 and the next one player 2 (`patches/host-z-player-order.patch`). Some handhelds always list a virtual
  controller that nobody holds, and it took player 1's place from the console's own buttons. If you change to another controller
  while you play, it is player 2 until you restart the game.
- When the game falls behind, the Android app asks the system for a higher minimum processor speed, and only as much as the game needs
  (`patches/host-z-speed.patch`). On an AYANEO KONKR Pocket FIT this took the slowest menu scene from 27 to 50 fps. Some systems don't allow it, such as the
  AYN Thor's; there the game runs as before.
- Its own Android package name, so it installs beside the original.

The second game, in Spanish, is in [bionicle-heroes-gc-recomp-es](https://github.com/kalasyan/bionicle-heroes-gc-recomp-es).

## Playing on Android

You need Android 11 or newer on a 64-bit ARM device with Vulkan 1.1, and your own European disc.

1. Download the APK from the [latest release](https://github.com/kalasyan/bionicle-gc-recomp-eu/releases/latest) and install it. You can also [build it](#building).
2. Open it, tap **Choose Disc…** and pick your disc: ISO, GCM, NKit, RVZ, WIA, CISO or GCZ, or a ZIP, 7z or RAR with one inside.
3. The game follows the phone's language if the disc has it.

## Status

**Playable on Android** (version 0.1.3, tried on an AYN Thor and an AYANEO KONKR Pocket FIT).

| | |
| :--- | :--- |
| Language | Menus and subtitles checked in Spanish; the disc's other languages are untested |
| Speed | 50 fps, the European game's own speed, on both. It can dip for a moment when a heavy scene starts, such as the view from above before the title |
| Sound, movies, saving and loading | Work |
| Whole game | Not played to the end yet; the detailed checks cover the first level |
| Linux and Windows | Untested |

## Building

See [`docs/BUILDING.md`](docs/BUILDING.md). Use `--as-released`: the patch is made for the host version in `versions.json`.

## No game data

There is no game code or art in this repository. The app in the releases has the game's program translated to native code, but not
the disc or its art, sound or movies: it doesn't work without a disc. You need your own copy of the European disc.

## License

**GPL-3.0-only** (`LICENSE`), the same as the original. Third-party parts are in [`PROVENANCE.md`](PROVENANCE.md), with their
licenses in `LICENSES/`. BIONICLE belongs to its owners.
