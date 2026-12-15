**Note:** ABA's GitHub page was suspended for a while. It's back now, but it will take a few days to bring everything here up to date. The latest version is always at [abetterantivirus.com](https://abetterantivirus.com).

<div align="center">

# A Better Antivirus

ABA is a free infostealer detector for Windows, macOS and Linux. It plants fake passwords, crypto wallets, Discord tokens and browser logins where stealers look, and freezes any program that opens one. Use it alongside Windows Defender.

**It's not an antivirus. It's a better one.**

**[abetterantivirus.com](https://abetterantivirus.com)**

[![Download](https://img.shields.io/badge/download-abetterantivirus.com-30d158?style=flat-square)](https://abetterantivirus.com/download/)
[![Windows | macOS | Linux](https://img.shields.io/badge/Windows%20%7C%20macOS%20%7C%20Linux-0078D6?style=flat-square)](#install)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-lightgrey?style=flat-square)](LICENSE)
[![Discord](https://img.shields.io/badge/Discord-join%20the%20community-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/9SBt5BvGjh)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-support%20ABA-FF5E5B?style=flat-square&logo=kofi&logoColor=white)](https://ko-fi.com/vulnix)

<a href="docs/demo.mp4"><img src="docs/demo.gif" alt="A real Discord token stealer, Windows Defender off: ABA freezes it the moment it opens a bait" width="800"></a>

<sub>A real Discord token stealer with Windows Defender off. It went for a fake Discord token and was frozen 158 ms later.<br><a href="docs/demo.mp4">Watch the full video with sound (46 s)</a></sub>

</div>

Despite the name, **keep Windows Defender on.** Antivirus tries to stop malware from running; ABA is the tripwire for when something gets past it, and that's the part antivirus is bad at. ([How ABA compares](https://abetterantivirus.com/aba-vs-antivirus/))

**Come say hi on [Discord](https://discord.gg/9SBt5BvGjh)**: talk to the developer, suggest what ABA should catch next, or learn about malware and reverse engineering with a fun community. ABA is free and built in spare time; if it's useful to you, you can [support it](#support-aba) on [Ko-fi](https://ko-fi.com/vulnix).

**Found a bug?** Tell us on [Discord](https://discord.gg/9SBt5BvGjh) or by email at [hello@abetterantivirus.com](mailto:hello@abetterantivirus.com). Security problems: [security@abetterantivirus.com](mailto:security@abetterantivirus.com) (see [SECURITY.md](SECURITY.md)).

<p align="center"><img src="docs/app-frozen.webp" alt="The ABA app after a catch: a big “Frozen.” headline, and the program that opened a fake Discord login shown as a red virus inside a block of ice, with Kill it, Unfreeze once and It's mine" width="800"></p>

ABA comes with a desktop app on Windows, macOS and Linux: it shows your baits, shows each catch as it happens, and lets you kill the program, let it go once or trust it. [Try it in your browser](https://abetterantivirus.com/#demo) on made-up data.

<p align="center"><img src="docs/app-home.webp" alt="The app's home screen: Protected, 14 baits armed, shown as glowing gems on a green web" width="395">&nbsp;<img src="docs/app-report.webp" alt="The app's full report on a catch: a timeline of the two seconds that mattered, what to do now, and where the program was sending" width="395"></p>

## Install

On a Mac or Linux? See [Linux and macOS](#linux-and-macos-early).

### Installer (Windows 10/11, 64-bit)

Download **[ABA-Setup.exe](https://abetterantivirus.com/download/)** and double-click it. It carries both the x64 and Arm64 builds of `aba.exe`, asks no questions, and protects the PC right away with the recommended baits, Balanced protection and automatic updates. Then the ABA app opens with a short welcome tour that ends with a **safe test**. Running Setup again on an existing install updates or repairs ABA without changing your settings.

> Releases aren't code-signed, so Windows SmartScreen warns that the publisher is unknown. Check the file's SHA-256 against `SHA256SUMS.txt` on the [download page](https://abetterantivirus.com/download/) first:
> ```powershell
> (Get-FileHash .\ABA-Setup.exe -Algorithm SHA256).Hash
> ```
> If it matches, click **More info → Run anyway**.
>
> If Windows Defender or another antivirus **blocks** ABA-Setup.exe instead, install with the [PowerShell command](#powershell) below.

### PowerShell

Prefer the terminal (or want to pick every bait and response yourself)? **Or did Windows Defender or another antivirus block ABA-Setup.exe?** Antivirus programs sometimes block a new installer for a few days, until enough people have run it (each release is reported to them as a false positive). This command installs the same ABA, the app included, and gets updates the same way. In PowerShell (right-click Start, then **Terminal**):

```powershell
irm https://update.abetterantivirus.com/install.ps1 | iex
```

It downloads the latest release for your PC, checks that its 