<p align="center"><img src="res/batteryhub.png" width="112" alt="BatteryHub icon"></p>

<h1 align="center">BatteryHub v2.9</h1>

<p align="center">
<b>An ultra-lightweight Rust implementation of BatteryHub for Windows.</b><br>
Battery levels of your wireless mouse, headset, keyboard and controller, right on the taskbar,<br>
in <b>under 1 MB of RAM</b> and under half a second of CPU time a minute.
</p>

<p align="center">
<a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/ferloom/Wireless-Device-Battery-Monitor?label=download&logo=windows" alt="Latest release"></a>
<a href="../../releases"><img src="https://img.shields.io/github/downloads/ferloom/Wireless-Device-Battery-Monitor/total?label=downloads&logo=github" alt="Total downloads"></a>
<a href="../../actions/workflows/ci.yml"><img src="../../actions/workflows/ci.yml/badge.svg" alt="CI"></a>
<img src="https://img.shields.io/badge/written%20in-Rust-dea584?logo=rust" alt="Written in Rust">
<img src="https://img.shields.io/badge/license-GPL--3.0-blue" alt="GPL-3.0">
<a href="https://discord.gg/aVp2E7a9tb"><img src="https://img.shields.io/badge/chat-Discord-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
<a href="https://ferloom.lol/donate"><img src="https://img.shields.io/badge/support-donate-191C1F" alt="Support BatteryHub"></a>
</p>

<p align="center">
<img src="res/screenshot-card.png" width="300" alt="Hover card: Logitech PRO 2 LIGHTSPEED, 71%, about 3 d 13 h left, level bar, Logitech receiver, chart of the last 12 hours and a 12-hour forecast"><br>
<img src="res/screenshot-taskbar.png" width="402" alt="BatteryHub on the Windows 11 taskbar next to the notification area: headset 72%, mouse 71%">
</p>

<p align="center"><b>Questions, ideas or help: join the <a href="https://discord.gg/aVp2E7a9tb">BatteryHub Discord</a>.</b></p>

> [!CAUTION]
> ## BatteryHub is FREE. Never pay for it.
> **BatteryHub is free and will always stay free. Nobody should ever pay for it.**
>
> **If you paid someone for BatteryHub, you were scammed: ask them for a refund**, and report the seller where you bought it.
>
> Why this notice is here: the team found people **selling BatteryHub for money**. The owners never sold it and never would. That is also why the program says it is free after a new installation, and in its *Help* menu.
>
> The only official place to get it is this GitHub page: **[download the latest release](../../releases/latest)**. A [tip](https://ferloom.lol/donate) is always voluntary, never required.

> [!IMPORTANT]
> **This is a recode of krisgfx9/Wireless-Device-Battery-Monitor** (the C++ BatteryHub by krisgfx9), not a fork and not the original.
> It rewrites the original in Rust. The idea, the look of the taskbar strip and the device protocols all come from the original project, and the credit for them goes to its authors.
>
> **The original is back on GitHub:** [krisgfx9/Wireless-Device-Battery-Monitor](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor). The krisgfx9 account, suspended on 22 November 2026, has been restored. The original author also has the [original C++ BatteryHub's Discord](https://discord.gg/NcjNt4yE3q).
>
> This recode is still **not the original**, but it **is supported and will stay supported**: it keeps being developed and updated, with new devices added from [device requests](../../issues).

<p align="center"><b>Made with ❤️ by <a href="https://github.com/ferloom">ferloom</a></b> (with the help of Claude AI)</p>

---

## Contents

[Download](#download) · [Support the project](#support-the-project) · [Problem with a new version?](#problem-with-a-new-version-downgrade-and-report-it) · [Features](#features) · [Using it](#using-it) · [Your own language](#translations-create-your-own-language) · [Setup](#setup-install--update--uninstall) · [Resource usage vs. the original](#resource-usage-vs-the-original) · [Taskbar compatibility](#taskbar-compatibility) · [Supported devices](#supported-devices) · [Unsupported devices](#unsupported-devices) · [Testing](#testing) · [Building](#building-from-source) · [Code signing policy](#code-signing-policy) · [Privacy](#privacy) · [Contributors](#contributors) · [License](#license)

## Download

Get **`BatteryHub-Taskbar-Setup-v2.9.exe`** (or the ARM64 one, see below) from the [**latest release**](../../releases/latest), run it and click **Install**.

- No administrator rights needed (per-user install).
- **Which file?** Normal PCs (Intel / AMD, x64): `BatteryHub-Taskbar-Setup-v2.9.exe`. Windows on ARM (Snapdragon and the like; *Settings → System → About → System type* says "ARM-based"): `BatteryHub-Taskbar-Setup-v2.9-arm64.exe`. Updates and *Install another version...* fetch the file of the same kind. The ARM64 build is made from the same source but has **not been tested on ARM hardware yet**; the CPU temperature (PawnIO, x86 registers) is not available on ARM, the other sensors and devices are.
- Already installed? Use *Check for updates...* in the right