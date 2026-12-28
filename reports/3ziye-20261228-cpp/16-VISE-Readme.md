<div align="center">

<img alt="VISE — VI Script Extender" src="docs/assets/banner.jpg" width="100%">

<br/>

[![Latest Release](https://img.shields.io/github/v/release/letilav0/VISE?style=flat-square&label=Download&color=ec4899)](https://github.com/letilav0/VISE/releases/latest)
[![Fluxer Community](https://img.shields.io/badge/Fluxer-Join%20Community-5865F2?style=flat-square)](https://fluxer.gg/qVj9nZUv)
[![Windows + Linux CI](https://img.shields.io/github/actions/workflow/status/letilav0/VISE/offline-smoke.yml?branch=main&style=flat-square&label=CI&logo=githubactions&logoColor=white)](https://github.com/letilav0/VISE/actions/workflows/offline-smoke.yml)
[![Natives](https://img.shields.io/badge/1.0.2.1%20Natives-6%2C829%2F6%2C829%20Verified-f59e0b?style=flat-square)](https://letilav0.github.io/VISE/)
[![C ABI](https://img.shields.io/badge/C%2FC%2B%2B%20SDK-ABI%201.7-06b6d4?style=flat-square)](docs/abi.md)
[![Platforms](https://img.shields.io/badge/Windows%20%7C%20Linux-45%2B%20Runners%20%C2%B7%208%20Launchers-6366f1?style=flat-square)](#install-30-seconds)
[![License](https://img.shields.io/github/license/letilav0/VISE?style=flat-square&color=10b981)](LICENSE)

<br/>

**English** | [Русский](README.ru.md) | [Türkçe](README.tr.md) | [한국어](README.ko.md)

<br/>

[Install](#install-30-seconds) &nbsp;&middot;&nbsp;
[Menu Preview](#vise-menu-preview) &nbsp;&middot;&nbsp;
[Controls](#controls) &nbsp;&middot;&nbsp;
[Installing Mods](#installing-mods) &nbsp;&middot;&nbsp;
[Making Mods](#writing-a-mod) &nbsp;&middot;&nbsp;
[Fluxer Community](https://fluxer.gg/qVj9nZUv) &nbsp;&middot;&nbsp;
[Native DB Portal](https://letilav0.github.io/VISE/) &nbsp;&middot;&nbsp;
[Changelog](CHANGELOG.md) &nbsp;&middot;&nbsp;
[Technical Details](#technical-overview)

</div>

---

**VISE** (*VI Script Extender*) is an open-source mod loader, scripting framework (**hot-reloadable Luau** + **C++ `.asi`/`.so`** + **ViceHook & ScriptHook-VI mod compatibility**), and built-in trainer menu (`vise-menu.asi`) for offline single-player GTA VI (`1.0.2.1`).

It works out of the box on **VODKA**, **LarpCity**, **CNF-Larp**, **DILIH**, **Jaxe**, **Sousa**, **LARPSLOP**, **ReVIctory**, **Vesper**, **VIctory**, and **Linux (`PengVIn` / `xmem`)** — including **VODKA Launcher** and **AmericasLauncher** builds — no patching the game exe, no extra dependencies, just drag and drop. Join the official [**VISE Fluxer Community**](https://fluxer.gg/qVj9nZUv) for mod releases, troubleshooting, and scripting discussion.

---

## Install (30 Seconds)

### Windows

The installers recognize Aura, VODKA and VODKA RDNA, Tequila, LarpCity, CNF-Larp, Larp-AMD, DILIH, Jaxe, Sousa, MiniXS, LARPSLOP, GIMZZY, ReVIctory, Vesper, VIctory, Foxhound, Darner, OceanDrive, Anachronic, and newer forks such as DarlingLucia, JustCity, Clancy, Kestrel-Next, and Project ReVIve.

- **Using VODKA `0.7.0+` or Ignition `1.3.11`?** VODKA includes a built-in **Mods → VISE** manager tab, and Ignition's **Mods** tab can auto-install and update VISE in one click.
- **Manual / 1-Click Installer:**
  1. Go to [**Releases**](https://github.com/letilav0/VISE/releases/latest) and download **`VISE-Runner-Bundle-*-windows-x64.zip`** *(includes VISE Core + built-in **VISE Menu** + **PC Mouse & Keyboard (`vise-mnk.asi`)** + **Runtime VFS (`vise-vfs.asi`)** + **Runtime Textures (`vise-textures.asi`)** + **Luau script loader** + **ViceHook/ScriptHook-VI compatibility** + **`Install-VISE.cmd`**)*.
  2. **Extract the entire ZIP and double-click `Install-VISE.cmd`.** It backs up any pre-existing `xinput1_4.dll` and preserves `vise.ini`, plugin settings, and custom mods. You can also use `Install-VISE.cmd /install "<dir>"` and `/uninstall "<dir>"` or copy the files next to your runner executable.

Automatic detection includes VODKA Launcher, Tequila Launcher, AmericasLauncher, Ignition, XSEmu, VILauncher, ViceLauncher, MiniXS Launcher, and LARP Launcher. It can also find a renamed runner when a marked `bin\` folder or an AmericasLauncher build directory contains a single eligible executable. If a folder contains only raw GTA VI game data, select the folder that holds the runner instead.

| Runner | Where to drop the files |
| :--- | :--- |
| **VODKA / VODKA Launcher** | Folder containing `vodka.exe` *(auto-detected by `Install-VISE.cmd`)* |
| **Tequila / Tequila Launcher** | Folder containing `tequila.exe`, beside `tequila-launcher.exe` *(auto-detected by `Install-VISE.cmd`; not the `native\` folder)* |
| **Aura** | `AURA\engine\` in v1.1.0, beside `aura.exe` |
| **LarpCity / CNF-Larp / Larp** | `Larp\bin\` *(same folder as `larp.exe`)* |
| **DILIH / Jaxe / Sousa / MiniXS** | Folder containing the runner executable, such as a package's `bin\` folder |
| **AmericasLauncher** | Under `%LOCALAPPDATA%\AmericasLauncher\sources\<runner>\` or the configured custom runners directory, beside the installed or built runner |
| **LARPSLOP** | `LARPSLOP\` *(same folder as `larp.exe`)* |
| **ReVIctory / VIctory** | Fol