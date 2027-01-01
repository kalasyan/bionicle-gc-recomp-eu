# Provenance

Modified from https://github.com/thebabyhippo303/Bionicle-GC-Recomp at commit `3fec30cf4772ba0dddd810df5aac6b38cffff251`, by the Nimbus Recomp Project, GPL-3.0-only.

## Game input (not in this repository)

- BIONICLE, GameCube, Europe, `GVOP69`. SHA-256 of `main.dol`: `200f0b26474fd44b85ad80948fcba20150a0a802eca4bc8f81185362581f195f`

`build.py` checks the game ID and `main.dol` before it uses a disc.

## Parts fetched when building

| Part | Source | Revision |
| :--- | :--- | :--- |
| Host | https://github.com/thebabyhippo303/Kami-No-Shinden | `5edcd97a8040bb4d02544514998df20b15785244`, with `patches/host-pal.patch`, `patches/host-z-held-disc.patch`, `patches/host-z-player-order.patch` and `patches/host-z-speed.patch` |
| Renderer | https://github.com/thebabyhippo303/eye-of-providence | `v0.1.21`; in the Android app its library opens Vulkan through ours, see below |
| Lifter | https://github.com/thebabyhippo303/Nimbus-Lifter | `3afce85e80091062fe991789825548c9d95c1408` |
| Shader list (Android) | https://github.com/thebabyhippo303/Bionicle-GC-Recomp, taken from the `v0.1.1` Android release | `1be64c22a2717ab099360464bc7389ed6f5e894371d48617304cd255e1026cb2` (file SHA-256) |
| SDL 3.4.10 | https://github.com/libsdl-org/SDL | `12b34280415ec8418c864408b93d008a20a6530687ee613d60bfbd20411f2785` (archive SHA-256) |

The Android app's `libsagas_live_graphics.so` is the published one with one name changed by `build.py`: `libvulkan.so` is now
`libvkfixn.so`, built from `launcher/android/vk_state.cpp`. That library passes everything on to the system's Vulkan and, on
Qualcomm GPUs, sends the draw settings again after each pipeline change. Without it an AYN Thor (Adreno 740, driver 676.53)
leaves out parts of the picture.

## Third-party files in this repository

| File | What it is | License |
| :--- | :--- | :--- |
| `launcher/src/stb_truetype.h` | Font drawing, by Sean Barrett | MIT or Unlicense |
| `launcher/src/tnrp_fonts.inc` | The Lato font, by Łukasz Dziedzic | OFL-1.1 |
| `launcher/import/src/launcher/vendor/zstd` | zstd, for compressed discs and the program's own package, by Meta Platforms, Inc. and affiliates | BSD-3-Clause |
| `launcher/import/src/launcher/vendor/lzma` | LZMA SDK, for 7z archives and compressed discs, by Igor Pavlov | LZMA-SDK-9.22 |
| `launcher/import/src/launcher/vendor/bzip2` | bzip2, for compressed discs, by Julian R Seward | bzip2-1.0.6 |
| `launcher/import/src/third_party/unrar` | UnRAR 7.3.2, opens RAR archives. It may not be used to make a RAR archiver, by Alexander Roshal | LicenseRef-UnRAR |

The icons are drawn by a program from the game's name and code. They contain no game art.
