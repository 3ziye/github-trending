# Silent Hill PC

[![Checks](https://github.com/keklick1337/silent-hill-pc/actions/workflows/check.yml/badge.svg)](https://github.com/keklick1337/silent-hill-pc/actions/workflows/check.yml)
[![Build Linux](https://github.com/keklick1337/silent-hill-pc/actions/workflows/build-linux.yml/badge.svg)](https://github.com/keklick1337/silent-hill-pc/actions/workflows/build-linux.yml)
[![Build Windows](https://github.com/keklick1337/silent-hill-pc/actions/workflows/build-windows.yml/badge.svg)](https://github.com/keklick1337/silent-hill-pc/actions/workflows/build-windows.yml)
[![Build macOS](https://github.com/keklick1337/silent-hill-pc/actions/workflows/build-macos.yml/badge.svg)](https://github.com/keklick1337/silent-hill-pc/actions/workflows/build-macos.yml)
[![Build Android](https://github.com/keklick1337/silent-hill-pc/actions/workflows/build-android.yml/badge.svg)](https://github.com/keklick1337/silent-hill-pc/actions/workflows/build-android.yml)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/RBnthNWfe)

A from-scratch engine that plays **Silent Hill** (PlayStation, 1999) on Windows, Linux, macOS and Android from **your own disc image**.

- **No game files included.** The first start reads your disc image and converts its models, textures, sound, video and font into `gamedata/` beside the game. Only the English game text is in the repository ([COPYRIGHT.md](COPYRIGHT.md), section 3). Without a disc image there is nothing to play.
- **Not an emulator, not a decompilation build.** The game's behaviour is written anew, with the community decompilation [silent-hill-decomp](https://github.com/shdecompilations/silent-hill-decomp) read as a description. Maps, events, characters, items and weapons are data and Lua in [`gamedata/`](gamedata/).
- **Plays like the original**, about 1:1: controls, camera, story, enemies, items and puzzles. Anything that changes the rules is an option marked `GAMEPLAY CHANGE`, off by default.
- **Not affiliated with Konami.** A personal, non-commercial project.

Discord for players, modders and contributors: [discord.gg/RBnthNWfe](https://discord.gg/RBnthNWfe).

## Screenshots

Vulkan renderer with ray tracing, 1920x1080, from the author's own disc.

<table>
  <tr>
    <td width="50%"><img src="docs/images/boss-fire.jpg" alt="School boss fight lit by fire"><br>The school boss fight: the fire is a light source, with soft ray-traced shadows on the grate floor.</td>
    <td width="50%"><img src="docs/images/foggy-street.jpg" alt="Foggy town street by day"><br>The foggy town by day: the fog and snow are kept, soft sun shadows fall through the fog.</td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/alley-match.jpg" alt="Opening alley lit by a match"><br>The opening alley lit only by Harry's match: warm flickering light and soft shadows.</td>
    <td width="50%"><img src="docs/images/sewer-reflection.jpg" alt="Flashlight in the dark by a wire fence"><br>In the dark only the flashlight shows the way, its light picked up by the wet floor.</td>
  </tr>
</table>

## Features

- **Instant loading**, 60 fps, widescreen, any resolution, windowed or borderless fullscreen.
- **Graphics presets** from `original` (the console's look) to `ultra_rtx` (HDR, volumetric fog, sun shadows, ray tracing), with the fog, the darkness and the flashlight kept. Renderers: OpenGL 3.3, Vulkan and SDL3 GPU.
- **Keyboard, mouse, controllers and touch**, all rebindable.
- **Mods** made of data and sandboxed Lua, switched on in *Options > Mods*, plus built-in modding tools (F2).
- **14 languages**: Arabic, Chinese (Simplified and Traditional), English, French, German, Italian, Japanese, Korean, Polish, Portuguese, Russian, Spanish, Turkish.
- **Optional gameplay changes** such as save anywhere and quick save, all off by default.

Status: in development. All 43 maps load and play; recorded routes are replayed tick for tick as regression tests. Linux is the main platform; the Windows build is cross-compiled and tested under Wine, so reports from real Windows machines are welcome. Bugs go to the [issues](https://github.com/keklick1337/silent-hill-pc/issues).

## What you need

- A disc image of **Silent Hill, NTSC USA, version 1.1 (`SLUS-007.07`)** made from your own disc: `.bin` + `.cue`, a `.bin` alone or a raw `.iso`, always with full 2352-byte sectors, or a `.zip` of them. An ordinary 2048-byte `.iso` does not work: it has lost the audio and video. PAL and Japanese discs are untested.
- Windows 10/11 (64-bit), Linux with glibc 2.39 or newer, macOS 13.3 or newer, or Android with Vulkan.
- A GPU with OpenGL 3.3, or Vulkan for the newer graphics. Without a GPU the game still runs, slowly, on the CPU.
- About 2 GB of free disk space (up to 2 GB more for the optional AI texture upscaling).

## Download and play

1. Get the latest build from the [Releases page](https://github.com/keklick1337/silent-hill-pc/releases): Windows `.zip`, Linux `.tar.gz`, macOS `