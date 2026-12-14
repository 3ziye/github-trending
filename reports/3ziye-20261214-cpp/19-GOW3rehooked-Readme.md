<p align="center"><img src="assets/logo.png" alt="GOW3rehooked" width="600"></p>

<p align="center"><i>“Your pawn has failed you, Gaia. Perhaps you should have chosen the other one!”</i></p>

---

![God of War III Rehooked title menu](assets/screenshots/title-menu.png)

GOW3rehooked lets you play God of War III Remastered on Windows and Linux PCs. The same developer who created the original GOW3 build for shadPS4 made it with a lot of love, care and obsession for performance.

No game code or assets are included. You need your own copy of the game.

<p align="center">
  <br>
  <a href="https://github.com/cuesta4/GOW3rehooked/releases/latest">
    <img src="assets/download-button.svg" alt="Download latest release" width="286" height="58">
  </a>
  <br><br>
</p>

> [!IMPORTANT]
> GOW3rehooked is independent from shadPS4. Please don't take questions or bug reports about it to the shadPS4 developers. Use the [Issues](../../issues) page of this repository.

<br>

[Requirements](#requirements) | [Installation](#installation) | [Performance](#performance) | [Features](#features) | [Settings](#settings) | [Troubleshooting](#troubleshooting) | [Opening issues](#opening-issues) | [Credits](#credits) | [License](#license)

<br>

## Requirements

<p align="center"><img src="assets/minimum-requirements.png" alt="Minimum requirements: Intel Core 4th-gen (Haswell) or AMD Ryzen 1000 CPU, NVIDIA GeForce GTX 950 or AMD Radeon 5300 GPU, 16 GB RAM, 48 GB storage" width="80%"></p>

| Component | Requirement |
| --- | --- |
| Operating system | Windows 10 or 11, or Linux x86-64 |
| Intel CPU | 4th-generation Core (Haswell) or newer for the standard build. |
| AMD CPU | Ryzen 1000 or newer for the standard build. |
| AMD GPU | Radeon RX 5300 (RDNA 1) or newer. Vega and Polaris: experimental. |
| NVIDIA GPU | GeForce GTX 950 or newer. |
| Intel GPU | UHD Graphics: experimental. Arc and Xe: untested. |
| Memory | 16 GB of RAM recommended |
| Game | God of War III Remastered, European (CUSA01715) or American (CUSA01623) release, updated to version 1.02 |

The standard build requires an x86-64-v3 CPU (including AVX2, BMI1/2, FMA, F16C, LZCNT and MOVBE). Six cores or more are recommended.

The experimental AVX1 build may work on some CPUs older than 4th-generation Intel Core or AMD Ryzen 1000. The same GPU requirements apply. Feel free to [report any issues](#reporting-bugs).

The renderer requires Vulkan 1.3 with depth clip control, push descriptors, conditional rendering, sparse buffer residency and min/max sampler filtering, and uses shader objects where the driver has them. Experimental fallbacks support older GPUs without them (AMD Vega/Polaris, Intel UHD Graphics; Arc/Xe untested, but should also work). Please update to the latest drivers. On Linux, Radeon also needs `VK_KHR_maintenance5`.

## Installation

Only use the AVX1 build if your CPU doesn't meet the requirements for the standard build.

### Windows

1. Download `GOW3rehooked-Windows-x86_64.zip` (standard) or `GOW3rehooked-Windows-x86_64-AVX1.zip` (AVX1) from the [Releases](../../releases/latest) page.
2. Extract the ZIP into the game folder, next to `eboot.bin`:

   ```text
   God of War III\
   ├── eboot.bin
   ├── sce_module\
   ├── sce_sys\
   ├── EXEC\ ...
   ├── gow3.exe
   ├── gow3_debug.cmd
   ├── licenses\
   └── _rehooked_\      shader recipes, upscaler libraries and Controller Display images
   ```

3. Run `gow3.exe`. The first few launches may show the [shader preparation screen](#shaders-prepared-in-advance).
4. Choose your settings under Rehooked in the title menu.

Windows releases check for updates at startup. Choose **Yes** to install the same CPU variant and reopen the game, or **No** to skip that release. To see the offer again, delete `_rehooked_/settings/skipped-release.txt`. The previous `gow3.exe` is kept as `gow3.update.old`.

### Linux

1. Download `GOW3rehooked-Linux-x86_64.zip` (standard) or `GOW3rehooked-Linux-x86_64-AVX1.zip` (AVX1) from the [Releases](../../releases/latest) page.
2. Extract the ZIP into the game folder, next to `eboot.bin`.
3. Run `./gow3.AppImage`.

On startup, release AppImages offer to install the latest version for your CPU variant. Choose **Yes** to update both AppImages and restart, or **No** to skip that release. The previous game AppImage is kept as `gow3.AppImage.old`. To see a skipped release again, delete `_rehooked_/settings/skipped-release.txt` from the game folder.

If your extractor dropped the executable bits, run `chmod +x gow3*.AppImage`. On systems without FUSE, run `APPIMAGE_EXTRACT_AND_RUN=1 ./gow3.AppImage`. For [diagnostics](#reporting-bugs), use `./gow3_debug.AppImage` with the same prefix if needed.

For a source build, use Clang and LLD, a C++23 standard library such as libstdc++ 14, CMake, Ninja, NASM, Vulkan headers 1.4.328 or newer, `glslc`, shaderc, glslang, SPIRV-Tools, and libunwind. The [workflow](.github/workflows/windows.yml) lists the Ubuntu 24.04 packages. Run `bash build-fast.sh --relea