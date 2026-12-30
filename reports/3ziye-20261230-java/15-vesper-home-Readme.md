<div align="center">

<picture>
  <source type="image/avif" srcset="screenshots/vesper-home-two-minutes.avif">
  <img src="screenshots/v6-spotlight.webp" alt="Two minutes of Vesper Home: full-screen movie artwork above a small app dock, shelves with posters and Live TV" width="100%">
</picture>

<br>

# Vesper Home

A home screen that fills your TV with film art.<br>
For Android TV, Google TV and NVIDIA Shield, and also [on Fire TV](#what-works-on-each-tv). No ads, no tracking, no Vesper account.

[![Latest version](https://img.shields.io/github/v/release/KC900/vesper-home?label=latest&style=flat-square&color=e2703a)](https://github.com/KC900/vesper-home/releases/latest)
[![Downloads](https://img.shields.io/endpoint?style=flat-square&url=https%3A%2F%2Fgist.githubusercontent.com%2FKC900%2F012464a16aed66a57a3b38df3ab3c80f%2Fraw%2Fvesper-downloads.json)](https://github.com/KC900/vesper-home/releases)
[![Licence: GPL-3.0](https://img.shields.io/badge/licence-GPL--3.0-2f81c7?style=flat-square)](LICENSE)

<br>

[**Download latest APK**](https://github.com/KC900/vesper-home/releases/latest) &nbsp;·&nbsp; Downloader code: **`4975548`**

<sub>[Install](#install) &nbsp;·&nbsp; [Your TV](#what-works-on-each-tv) &nbsp;·&nbsp; [Guides](#guides) &nbsp;·&nbsp; [Changelog](CHANGELOG.md)</sub>

</div>

<br>

One title fills the screen and your apps sit in a small dock below it. Press **OK** on a film to read about it, then open it in [Nuvio](https://nuvio.tv), Stremio or [VesperTV](https://github.com/NoXqc/VesperTV) with your own sources. Your Nuvio collections can each have a shelf on Home. If your player shares progress, Continue watching picks up where you left off. Vesper hosts no video itself.

You can try it as a normal app first, before you replace your TV's Home screen. The menus come in English, Dutch, French, German, Italian, Spanish, Portuguese (Brazil) and Polish.

<br>

<p align="center">
  <img src="screenshots/v8-browse.jpg" alt="Watchlist shelf at the bottom of Home with Dune: Part Two in focus and its backdrop behind it" width="100%">
  <br>
  <sub><b>Press Down for a shelf.</b> The whole screen follows the title you're on.</sub>
</p>

<br>

<p align="center">
  <img src="screenshots/v6-details.jpg" alt="Details page for Dune: Part Two showing cast, More from Dune and More like this" width="100%">
  <br>
  <sub><b>Press OK for its page.</b> Pick an actor or the director to see what else they made.</sub>
</p>

<br>

<p align="center">
  <img src="screenshots/v6-ambient-godfather.jpg" alt="Ambient mode showing La La Land full screen with the film's logo, and the time and weather in the corner" width="100%">
  <br>
  <sub><b>Press nothing and the buttons fade away.</b> The film stays, with the clock and the weather. This is Ambient. It's off until you pick a time in Settings.</sub>
</p>

<br>

<a id="install--setup"></a>
<a id="set-up-your-tv"></a>
<a id="on-the-tv-recommended"></a>
## Install

You need Android 8 or newer, or a Fire TV with Fire OS 7 or newer. The newest Fire TV sticks run Vega OS and can't install Vesper: the 4K Select, the 2026 Stick HD and the 2026 Stick 4K (3rd generation).

1. On your TV, enter **`4975548`** in **Downloader by AFTVnews**, or get `VesperHome.apk` from [the latest release](https://github.com/KC900/vesper-home/releases/latest). If the TV blocks Downloader, allow it under **Install unknown apps** in the TV's settings.
2. Open **Vesper Home** and pick **Set up Vesper**. Scan the QR code with a phone on the same Wi-Fi to add a free [TMDB API key](https://www.themoviedb.org/settings/api), or type it on the TV. Most of the film art needs it.
3. When you like it, set Vesper as your **Default home app** and turn on **Vesper Home button** in the same checklist. On Android 13 and newer, first [unlock that button with your phone](docs/help-and-privacy.md#unlock-the-home-button-with-your-phone): the TV needs **Wireless debugging** and the same Wi-Fi as your phone. On a Fire TV, skip this step and open Vesper like any other app, or see [Fire TV with a computer](docs/help-and-privacy.md#fire-tv-with-a-computer) if you want the Home button too.

To go back on a TV with Google's launcher, use **Settings → Device & remote → Uninstall Vesper**, so your old home screen comes back. On another Android TV, choose another home app first, then uninstall Vesper. On a Fire TV, uninstall it like any app. [More about going back](docs/help-and-privacy.md#updating-and-going-back).

<a id="what-works-on-each-tv"></a>
## What works on your TV

| | Android TV, Google TV, Shield | Fire TV |
|---|---|---|
| Film art, search, Live TV, profiles | Yes | Yes, as an app |
| The Home button opens Vesper | Yes. [Android 13+ setup](docs/help-and-privacy.md#unlock-the-home-button-with-your-phone) | Only after [a setup with a computer](docs/help-and-privacy.md#fire-tv-with-a-computer) |
| Remote buttons with a job | Yes, with **Vesper Home button** on | Only after [a setup with a computer](docs/help-and-privacy.md#fir