<h1 align="center">
  <br>
  <a>
  <img src="assets/logo.svg" alt="Leonida Continued" width="200">
</a>

  <br>
  <b>Leonida Continued</b>
  <br>
</h1>

<h4 align="center">Grand Theft Auto VI (Xbox Series) running on Windows, from your own copy.
</h4>

<p align="center">
  <a href="docs/i18n/README.md">Other languages</a> |
  <a href="#where-it-stands">Status</a> |
  <a href="#playing-it">Playing it</a> |
  <a href="#known-problems">Known problems</a> |
  <a href="#the-rest-of-the-repository">The rest of the repository</a> |
  <a href="#want-to-help">Want to help?</a> |
  <a href="#credits">Credits</a> |
  <a href="#license">License</a> |
  <a href="https://discord.gg/ETf4qj5acN">Discord</a> |
  <a href="https://t.me/mandyport">Telegram</a>
</p>

Leonida runs the Xbox Series version of Grand Theft Auto VI on a Windows PC. The console's CPU is x86-64 like a
PC's, so the game's own code is loaded and run natively; the console's system software is reimplemented, and its
graphics programs are translated for the PC's graphics card. You load a save and play in the open world.

The game is played on the **Direct3D 12 runtime in [`d3d12/`](d3d12/README.md)** (`leonida.exe`), which grew
from [VIctory](https://github.com/Marvisak/VIctory) and its forks. It builds itself on your PC and translates the
game's shaders itself: you need neither the large shader and asset build nor the second runtime described under
[*The rest of the repository*](#the-rest-of-the-repository).

> [!IMPORTANT]
> This repository **does not contain the game, keys or an executable**, and it does not explain how to get them. You
> need your own copy, with its files already readable on disk. Nothing here decrypts or works around any protection,
> and nothing goes online. Everything it creates (translated shaders, caches, extracted assets and your saves) comes
> from your game and stays on your PC. Never share those files.

> [!NOTE]
> **This is a continuation of [NotRexed's Leonida project](https://github.com/ProjectLeonida/Leonida).** The original
> author has left the project, and development continues here with its full commit history. Credit for the work up to
> that point belongs to NotRexed and the contributors listed in the history.

Discord: https://discord.gg/ETf4qj5acN · Telegram: https://t.me/mandyport

<a id="project-status"></a>

## Where it stands

**Playable in the open world, at about half the frame rate of the console.** Measured by the maintainer on
2026-11-28 (this project's own numbers, not quoted from another project):

| | |
|---|---|
| PC | Ryzen 5 7600X (6 cores), GeForce RTX 4060 Ti 16 GB (driver 616.64), 32 GB of RAM, Windows 11 |
| Settings | the defaults: Series X profile, 2560x1440 output, the game's own dynamic resolution (1080 to 1440 lines rendered) and its own upscaler |
| Rendered frame rate | **16 to 18 frames a second** standing at the test save's spot on 2026-11-29 (median frame 57 to 60 ms in two series, about 10,500 draws a frame): the game's own dynamic resolution sits at its 1080-line floor there. Held at 1440 lines (`-Resolution 1440`) the same series took 66 to 68 ms (about 15 frames a second). The graphics card is busy about 92% of the frame, and the thread that hands the game's work to it about 56 ms: both have to fall for 30 |
| With frame generation | on by default on RTX 40 and 50 cards: twice the frames are shown, held to 28 a second by NVIDIA Reflex and paced evenly. It looks smoother; the game still reacts at the rendered rate |
| Goal | a steady 30 rendered frames a second at Series X settings. **Not reached yet**: the frame rate is what most of the work goes into |
| What works | loading a save into the open world; walking, driving, the phone, the HUD, the map, the weapon wheel and the pause menu; sound; Xbox and PlayStation pads (with matching button prompts) and keyboard and mouse; saving |
| Not measured | how far the story plays, and how long a session lasts |

On 2026-11-27 the same spot measured 12 to 13 frames a second, and `main` of that morning about 10.

## Playing it

### What you need

- **Your own copy** of the Xbox Series package, version 1.0.2.1, with its files readable on disk (the folder that
  holds `game_scarlett_master.exe`).
- **Windows 10 or 11, x64**, with a CPU that has AVX2.
- **A Direct3D 12 graphics card with shader model 6.6 and mesh shaders**, NVIDIA or AMD. DLSS and frame generation
  need an NVIDIA RTX card (frame generation an RTX 40 or 50).
- **[Rust](https://rustup.rs/)** (rustup installs the pinned toolchain, 1.98.1, by itself) and **Visual Studio 2022
  Build Tools** with *Desktop development with C++*: the runtime is built on your PC the first time.
- **[Python 3.12+](https://www.python.org/downloads/)** for the launcher window (optional).

### Starting it

1. Download this repository: `git clone https://github.com/ProjectLeonida/mandy` (or the ZIP).
2. **NVIDIA cards:** double-click `d3d12\Get-NVIDIA-DLSS.cmd` once. It fetches the few NVIDIA files DLSS and f