# Silent Hill PC

[![Checks](https://github.com/keklick1337/silent-hill-pc/actions/workflows/check.yml/badge.svg)](https://github.com/keklick1337/silent-hill-pc/actions/workflows/check.yml)
[![Build Linux](https://github.com/keklick1337/silent-hill-pc/actions/workflows/build-linux.yml/badge.svg)](https://github.com/keklick1337/silent-hill-pc/actions/workflows/build-linux.yml)
[![Build Windows](https://github.com/keklick1337/silent-hill-pc/actions/workflows/build-windows.yml/badge.svg)](https://github.com/keklick1337/silent-hill-pc/actions/workflows/build-windows.yml)
[![Build macOS](https://github.com/keklick1337/silent-hill-pc/actions/workflows/build-macos.yml/badge.svg)](https://github.com/keklick1337/silent-hill-pc/actions/workflows/build-macos.yml)
[![Build Android](https://github.com/keklick1337/silent-hill-pc/actions/workflows/build-android.yml/badge.svg)](https://github.com/keklick1337/silent-hill-pc/actions/workflows/build-android.yml)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/RBnthNWfe)

**Discord:** the project's server for players, modders and contributors — [discord.gg/RBnthNWfe](https://discord.gg/RBnthNWfe).

A from-scratch engine that plays **Silent Hill** (PlayStation, 1999) on Windows, Linux and macOS from **your own disc image**.

- **No game files are in this repository or in any release, except the English game text** (and the screenshots below, which show the game's art). On the first start the game reads your disc image (NTSC USA v1.1, `SLUS-007.07`) and converts its models, textures, sound, video and font into a `gamedata/` folder beside the executable. The English messages and item texts are in `gamedata/text/en/` ([COPYRIGHT.md](COPYRIGHT.md), section 3). Without a disc image there is nothing to play.
- **It is not an emulator and not a decompilation build.** The engine holds no code of the original game and no PlayStation emulation. The game's behaviour was written anew, with the community decompilation [silent-hill-decomp](https://github.com/shdecompilations/silent-hill-decomp) read as a description of that behaviour. The rules of Silent Hill itself — maps, events, characters, items, weapons — are data and Lua scripts in [`gamedata/`](gamedata/).
- **Not affiliated with Konami.** Silent Hill is © Konami. This is a personal, non-commercial project; see [COPYRIGHT.md](COPYRIGHT.md).

## Screenshots

Vulkan renderer with ray tracing, 1920x1080, from the author's own disc.

<table>
  <tr>
    <td width="50%"><img src="docs/images/boss-fire.jpg" alt="School boss fight lit by fire"><br>The school boss fight: the fire is a light source, with soft ray-traced shadows on the grate floor.</td>
    <td width="50%"><img src="docs/images/foggy-street.jpg" alt="Foggy town street by day"><br>The foggy town by day: the fog and snow are kept, soft sun shadows fall through the fog.</td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/alley-match.jpg" alt="Opening alley lit by a match"><br>The opening alley lit only by Harry's match: warm flickering light and soft shadows.</td>
    <td width="50%"><img src="docs/images/sewer-reflection.jpg" alt="Flashlight reflected in sewer water"><br>The flashlight reflected in the sewer water (ray-traced reflections).</td>
  </tr>
</table>

## Status

In development. The goal is the original game "about 1:1" — controls, camera, story, enemies, items and puzzles as on the console — with the conveniences listed below; frame-exact console timing is not a goal.

- All 43 maps of the game are data in `gamedata/maps/` and are loaded and stepped by an automated sweep; recorded routes (school, hospital, sewers, the Otherworld, bosses and others) are replayed tick-for-tick as regression tests ([docs/TESTING.md](docs/TESTING.md)).
- Known differences from the original: [below](#differences-from-the-original). Bugs: [issues](https://github.com/keklick1337/silent-hill-pc/issues).
- Linux is the development platform. The Windows build is cross-compiled with mingw-w64 and tested under Wine; reports from real Windows machines are welcome. macOS builds natively with Apple Clang and plays the recorded routes identically to Linux. An Android build (APK for arm64-v8a, armeabi-v7a, x86_64 and x86, Vulkan only) starts, imports a zipped disc image and plays with on-screen touch controls or a gamepad (see [Touch controls](#touch-controls); [docs/BUILDING.md](docs/BUILDING.md), section 5).
- Only the NTSC USA v1.1 disc is supported. PAL and Japanese discs are untested.

## Features

- **Instant loading**: no disc-speed waits (the console's pace can be switched back on in the config).
- **Graphics presets** `original`, `enhanced` (default), `high`, `ultra`, `ultra_rtx`, and `ultra_upscaled`, `ultra_rtx_upscaled` with the experimental model and texture upscaling: resolution scale, anti-aliasing, filtering, shadows, lighting, and on Vulkan HDR, temporal anti-aliasing, volumetric fog, ray tracing and (experimental)