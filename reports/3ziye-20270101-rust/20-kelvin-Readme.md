<p align="center">
  <a href="https://trykelvin.app/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
      <img alt="Kelvin" src=".github/assets/banner-light.svg" width="52%">
    </picture>
  </a>
</p>

<h3 align="center">PCB design, reimagined.</h3>

<p align="center">An open-source editor for KiCad 10 projects.<br>Six views, one window. Built in Rust.</p>

<p align="center">
  <a href="https://github.com/hridaya423/kelvin/releases/latest"><img alt="Download the latest beta" src="https://img.shields.io/github/v/release/hridaya423/kelvin?style=flat-square&amp;label=beta&amp;labelColor=252525&amp;color=b05420"></a>
  <a href="LICENSE"><img alt="GPL-3.0-or-later" src="https://img.shields.io/badge/license-GPL--3.0--or--later-6b665f?style=flat-square&amp;labelColor=252525"></a>
</p>

<p align="center">
  <strong><a href="#download">Download</a></strong> · <a href="#from-schematic-to-assembly">Tour</a> · <a href="#agents">Agents</a> · <a href="#speed">Benchmarks</a>
</p>

<p align="center">
  Sponsored by<br>
  <a href="https://neon.com"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/neon-dark.svg"><img alt="Neon" src=".github/assets/neon-light.svg" height="52"></picture></a>
</p>

<a href=".github/assets/board-and-3d.png">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset=".github/assets/board-and-3d.png">
    <img src=".github/assets/board-and-3d.webp" width="100%" alt="U3, a 7805 voltage regulator, appears first in the schematic and then on the PCB. The view pulls back to show the layout beside the rotating 3D board.">
  </picture>
</a>

<p align="center"><sub>Follow U3 from schematic to board. <a href="https://raw.githubusercontent.com/hridaya423/kelvin/main/.github/assets/board-and-3d.webp">Replay</a> · <a href="https://trykelvin.app/">Website</a></sub></p>

<a id="install"></a>

## Download

Kelvin [opens and saves KiCad 10 files directly](https://trykelvin.app/kicad/#compatibility). You can also [import boards and schematics from 14 other tools](https://trykelvin.app/manual/from-kicad-and-altium/#import-a-board-or-schematic). [Find your editor or file extension](https://trykelvin.app/compare/) to see what to export and how to check the result.

| Kelvin 0.3.5 beta | Size |
| --- | ---: |
| **[macOS (DMG)](https://github.com/hridaya423/kelvin/releases/download/v0.3.5/Kelvin-macos-arm64.dmg)** · Notarized<br>11+ · Apple silicon | 167.2 MB |
| **[Windows (EXE)](https://github.com/hridaya423/kelvin/releases/download/v0.3.5/Kelvin-windows-x64.exe)** · Unsigned<br>10 or 11 · x64 | 118.2 MB |
| **[Linux (tar.xz)](https://github.com/hridaya423/kelvin/releases/download/v0.3.5/Kelvin-linux-x86_64.tar.xz)** · Unsigned<br>x86_64 · glibc 2.35+ | 126.1 MB |
| **[Linux (AppImage)](https://github.com/hridaya423/kelvin/releases/download/v0.3.5/Kelvin-linux-x86_64.AppImage)** · Unsigned<br>One file · no automatic updates | 171.5 MB |

On Arch Linux, you can also install [`kelvin-bin` from the AUR](https://aur.archlinux.org/packages/kelvin-bin), a community package of the Linux build.

<details>
<summary><strong>First launch on macOS, Windows and Linux</strong></summary>

- **Mac** · Drag Kelvin to Applications. Apple has notarized both the signed app and disk image.
- **Windows** · Extract the files and run `Kelvin.exe`.
- **Linux** · Extract the archive and run `Kelvin/kelvin`, or make the AppImage executable and run it. Simulation works out of the box: the package carries ngspice.

</details>

From 0.2.1 on, Kelvin [updates itself](https://trykelvin.app/manual/window/#updates). If you have 0.2.0, or if 0.2.1 quits when you open it, download 0.3.5 once.

[Release notes](https://github.com/hridaya423/kelvin/releases/tag/v0.3.5) · [Known limits](docs/release/0.2.0-notes.md) · [SHA-256](https://github.com/hridaya423/kelvin/releases/download/v0.3.5/SHA256SUMS)

> [!WARNING]
> Open a **copy** of your project in the beta. Kelvin reads and writes KiCad files, and the two editors can report different violations. [Check the differences](docs/deviations.md) before fabrication.

## From schematic to assembly

Open **Demo projects** and choose **pic_programmer** to follow along. Select the voltage regulator **U3** in the schematic, then switch to **Board**. Kelvin takes you to the same part on the PCB.

### One search for parts, nets and commands

Press **⌘K** on Mac or **Ctrl+K** on Windows and Linux. Search for a part like `R1`, a net or a command. Try `Via Stitching`, `Panelizer` or `Open in Blender`.

<p align="center">
  <a href=".github/assets/circuit.webp"><img width="49%" src=".github/assets/circuit.webp" alt="Schematic showing PC-DATA-OUT passing through U2B to DATA-RB7"></a>
  <a href=".github/assets/search.webp"><img width="49%" src=".github/assets/search.webp" alt="Kelvin finds R1, a 10K resistor, alongside matching parts and nets"></a>
</p>

### Route with the 3D view open

Split the window to keep the assembl