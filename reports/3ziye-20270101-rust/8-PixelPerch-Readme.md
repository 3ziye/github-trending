<div align="center">

<img src="package/content/Assets/logo.png" width="88" alt="PixelPerch's logo">

# PixelPerch

**A Dynamic Island, a glass dock, and its own Start, Search and Alt+Tab for Windows 11 and 10.<br>One 3 MB file, written in Rust.**

[![Latest release](https://img.shields.io/github/v/release/Rover1218/PixelPerch)](https://github.com/Rover1218/PixelPerch/releases/latest)
[![Stars](https://img.shields.io/github/stars/Rover1218/PixelPerch?style=flat&color=EAB308)](https://github.com/Rover1218/PixelPerch/stargazers)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue)](LICENSE)
![Windows 11 and 10, x64 and ARM64](https://img.shields.io/badge/Windows-11%20%7C%2010%20%C2%B7%20x64%20%7C%20ARM64-0078D4)
[![Discord](https://img.shields.io/badge/Discord-join%20us-5865F2?logo=discord&logoColor=white)](https://discord.gg/HwNubv9J5U)
[![CodeRabbit reviews](https://img.shields.io/coderabbit/prs/github/Rover1218/PixelPerch?label=CodeRabbit%20reviews&color=FF570A)](https://www.coderabbit.ai)

### [⬇ Download](https://github.com/Rover1218/PixelPerch/releases/latest/download/PixelPerch-Setup.exe) · [Microsoft Store](https://apps.microsoft.com/detail/9P2959VB9726) · [What's new](https://github.com/Rover1218/PixelPerch/releases/latest)

![Start opens from the dock, Search finds an app as it is typed, live windows glide past with Alt+Tab, and the island opens with music and a reminder](docs/pictures/film.webp)

</div>

PixelPerch sits at the top of your screen as a small pill with the time. Point
at it and it opens: music, search, clipboard history, notes, reminders, quick
settings and more. Switch on the rest if you like it, one by one: a glass dock
in the place of the taskbar, and a Start, a Search and an Alt+Tab of its own.

- **Light.** One file of 3 MB. With the island, the dock, Start, Search and
  Alt+Tab all on, Task Manager shows about 50 to 70 MB of memory, and next to
  no processor time while you don't use it.
- **Private.** No account and no tracking. What it keeps stays in one folder on
  your PC.
- **Out of the way.** It hides for games and fullscreen videos, and shrinks to
  a thin line over maximised windows. It can also hide completely until you
  point at it, which is good for OLED screens.
- **Yours to undo.** Everything beyond the island is off at first. Each part has
  a switch, and turned off it gives you Windows' own back.

<table>
<tr>
<td width="50%"><img src="docs/pictures/start.png" alt="Start: the time over your wallpaper, the song that plays, your pins, and what you opened last"></td>
<td width="50%"><img src="docs/pictures/dock-search.png" alt="Search: a bar in the middle of the screen that grows with what it finds"><br><img src="docs/pictures/alt-tab.png" alt="Alt+Tab: live windows glide past, the chosen one large in the middle"></td>
</tr>
</table>

New in 1.4.2: **[Start, Search and Alt+Tab](#its-own-start-search-and-alttab)**. All three are off until you switch them on.

<a href="https://discord.gg/HwNubv9J5U"><img src="docs/pictures/discord.png" alt="Join our Discord: get help, show your desktop, and build PixelPerch with us"></a>

> **Free here on GitHub, forever.** The Microsoft Store version costs a one-time
> **1.99 USD**. It is the same app with the same features and the same updates.
> The price is for the convenience: Microsoft checks and signs it, so Windows
> shows no warning, and the Store updates it for you.
>
> **The only official downloads are here on GitHub and in the Microsoft Store.**
> Other websites aren't ours.
>
> **On an older version?** Please update to 1.4.2. Versions before 1.4.1 have two
> security problems that are fixed since.
>
> **Updates come about once a week.** Issues and pull requests are looked at every
> 7 days. The [latest release](https://github.com/Rover1218/PixelPerch/releases/latest)
> is always the main, stable one.

## Contents

[Install](#install) · [The island](#the-island) · [The dock](#the-dock) ·
[File preview](#file-preview) · [Updates](#updates) · [Uninstall](#uninstall) ·
[What goes online](#what-goes-online) · [Your data](#your-data) ·
[Questions](#questions) · [Build it yourself](#build-it-yourself) · [Contributing](#contributing) ·
[Sponsors](#sponsors) · [Licence](#licence)

## Install

There are two ways. Pick one, not both: only one copy runs at a time, and each
has its own settings.

| Your PC | What to take |
|---|---|
| Windows 11 | the Microsoft Store, or [PixelPerch-Setup.exe](https://github.com/Rover1218/PixelPerch/releases/latest/download/PixelPerch-Setup.exe) |
| Windows 11 on ARM (Snapdragon) | [PixelPerch-Setup-arm64.exe](https://github.com/Rover1218/PixelPerch/releases/latest/download/PixelPerch-Setup-arm64.exe) |
| Windows 10, version 2004 or later | the same two: the Microsoft Store, or [PixelPerch-Setup.exe](https://github.com/Rover1218/PixelPerch/releases/latest/download/PixelPerch-Setup.exe) |

<details>
<summary><b>What is different on Windows 10 and ARM64?</b></summary>

- **Windows 10** draws 