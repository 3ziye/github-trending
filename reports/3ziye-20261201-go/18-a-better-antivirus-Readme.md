<div align="center">

# A Better Antivirus

ABA is a free, open-source infostealer detector for Windows, macOS and Linux. It plants fake passwords, crypto wallets, Discord tokens and browser logins where stealers look, and freezes any program that opens one. Use it alongside Windows Defender.

**It's not an antivirus. It's a better one.**

**[abetterantivirus.com](https://abetterantivirus.com)**

[![Release](https://img.shields.io/github/v/release/vulnix0x4/a-better-antivirus?style=flat-square&color=30d158)](https://github.com/vulnix0x4/a-better-antivirus/releases/latest)
[![Tests](https://img.shields.io/github/actions/workflow/status/vulnix0x4/a-better-antivirus/ci.yml?branch=main&style=flat-square&label=tests)](https://github.com/vulnix0x4/a-better-antivirus/actions/workflows/ci.yml)
[![Downloads](https://img.shields.io/github/downloads/vulnix0x4/a-better-antivirus/total?style=flat-square&color=blue)](https://github.com/vulnix0x4/a-better-antivirus/releases)
[![Windows | macOS | Linux](https://img.shields.io/badge/Windows%20%7C%20macOS%20%7C%20Linux-0078D6?style=flat-square)](#install)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square)](LICENSE)
[![GitGem](https://gitgem.org/api/badge/github/vulnix0x4/a-better-antivirus.svg)](https://gitgem.org/github/vulnix0x4/a-better-antivirus)

<a href="docs/demo.mp4"><img src="docs/demo.gif" alt="A real Discord token stealer, Windows Defender off: ABA freezes it the moment it opens a bait" width="800"></a>

<sub>A real Discord token stealer with Windows Defender off. It went for a fake Discord token and was frozen 158 ms later.<br><a href="docs/demo.mp4">Watch the full video with sound (46 s)</a></sub>

</div>

Despite the name, **keep Windows Defender on.** Antivirus tries to stop malware from running; ABA is the tripwire for when something gets past it, and that's the part antivirus is bad at. ([How ABA compares](docs/comparison.md))

<p align="center"><img src="docs/app-frozen.webp" alt="The ABA app after a catch: a big “Frozen.” headline, and the program that opened a fake Discord login shown as a red virus inside a block of ice, with Kill it, Unfreeze once and It's mine" width="800"></p>

ABA comes with a desktop app on Windows, macOS and Linux. It shows your baits on a 3D map, shows each catch as it happens, and lets you kill the program, let it go once or trust it. Everything the `aba` command does is in the app too. [Try it in your browser](https://abetterantivirus.com/#demo) on made-up data.

<p align="center"><img src="docs/app-home.webp" alt="The app's home screen: Protected, 14 baits armed, shown as glowing gems on a green web" width="395">&nbsp;<img src="docs/app-report.webp" alt="The app's full report on a catch: a timeline of the two seconds that mattered, what to do now, and where the program was sending" width="395"></p>

## Install

On a Mac or Linux? See [Linux and macOS](#linux-and-macos-early).

### Installer (Windows 10/11, 64-bit)

Download **[ABA-Setup.exe](https://github.com/vulnix0x4/a-better-antivirus/releases/latest/download/ABA-Setup.exe)** and double-click it. It carries both the x64 and Arm64 builds of `aba.exe`, asks no questions, and protects the PC right away with the recommended baits, Balanced protection and automatic updates. Then the ABA app opens: its short welcome tour offers phone alerts, the [clipper](#clipboard-bait-windows) and [miner](#miner-trap-windows) traps and [NetShield](#netshield-windows-linux-macos) (off until you turn them on; the recommended ones are ready, so it's one click each) and ends with a **safe test**. Skip it and Home says "Finish setting up" until you do. Running Setup again on an existing install updates or repairs ABA without changing your settings.

> Releases aren't code-signed, so Windows SmartScreen warns that the publisher is unknown. Check the file's SHA-256 against `SHA256SUMS.txt` on [Releases](https://github.com/vulnix0x4/a-better-antivirus/releases/latest) first:
> ```powershell
> (Get-FileHash .\ABA-Setup.exe -Algorithm SHA256).Hash
> ```
> If it matches, click **More info → Run anyway**.

### PowerShell

Prefer the terminal (or want to pick every bait and response yourself)? In PowerShell:

```powershell
irm https://raw.githubusercontent.com/vulnix0x4/a-better-antivirus/main/install.ps1 | iex
```

It downloads the latest release for your PC, checks that its checksum list carries a valid signature from ABA's release key, checks the download against it, and installs the same way as ABA-Setup.exe ([read the script first](install.ps1) if you like): no questions, about a minute, then the ABA app opens with its welcome tour and the **safe test** (a harmless fake stealer reads a bait and you watch ABA freeze it). Afterwards `aba` works in the same PowerShell window. To pick every bait and response in the terminal instead, set `$env:ABA_ARGS = 'install'` first (or run `aba configure` later).

<p align="center"><img src="docs/setup.png" alt="The end of setup: e