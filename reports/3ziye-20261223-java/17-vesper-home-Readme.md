<div align="center">

<img src="screenshots/v6-spotlight.webp" alt="Vesper Home showing full-screen movie artwork above a small app dock" width="100%">

<br>

# Vesper Home

A home screen for Android TV, Google TV and NVIDIA Shield.<br>
No ads, no tracking, no Vesper account.

<br>

[**Download latest APK**](https://github.com/KC900/vesper-home/releases/latest) &nbsp;·&nbsp; Downloader code: **`4975548`**

<sub>[Watch 1-minute demo](https://raw.githubusercontent.com/KC900/vesper-home/main/screenshots/vesper-1.6.0.mp4) (15 MB) &nbsp;·&nbsp; [Install & setup](#install) &nbsp;·&nbsp; [Changelog](CHANGELOG.md)</sub>

</div>

<br>

Vesper Home runs on Android TV 8+, Google TV and NVIDIA Shield, with full-screen movie artwork and a small app dock along the bottom. Press **OK** on a movie or show in Spotlight, Search, or Watchlist to open its details page, then launch it in [Nuvio](https://nuvio.tv), Stremio or [VesperTV](https://github.com/NoXqc/VesperTV) using your own sources (Continue watching cards normally resume straight in the app they came from). Vesper hosts no video: films and shows open in your player app, and Vesper can play Live TV from the guide or your own sources.

You can test it as a normal app first before replacing your TV's Home screen. Add a free [TMDB API key](https://www.themoviedb.org/settings/api) for film artwork and details.

[Live TV & lists](#make-it-yours) &nbsp;·&nbsp; [With VesperTV](#with-vespertv) &nbsp;·&nbsp; [Discovery & playback](#movie-night) &nbsp;·&nbsp; [Apps & TV controls](#apps-and-tv-controls) &nbsp;·&nbsp; [Privacy](docs/help-and-privacy.md#privacy)

<br>

<p align="center">
  <img src="screenshots/v8-browse.jpg" alt="Watchlist shelf at the bottom of Home with Dune: Part Two in focus and its backdrop behind it" width="100%">
  <br>
  <sub><b>Browse one shelf at a time</b> (or toggle them all back on in Settings). Highlighting a title brings up its backdrop.</sub>
</p>

<br>

<p align="center">
  <img src="screenshots/v6-details.jpg" alt="Details page for Dune: Part Two showing cast, More from Dune and More like this" width="100%">
  <br>
  <sub><b>Details & filmographies.</b> Select a director or cast member to see their other movies and shows.</sub>
</p>

<br>

<a id="install"></a>
<a id="set-up-your-tv"></a>
## Install & setup

Vesper matches your TV's language (English, Dutch, French, German, Italian, Spanish, Portuguese (Brazil) and Polish).

<a id="on-the-tv-recommended"></a>

1. On your TV, enter **`4975548`** in **Downloader by AFTVnews** to install, or grab `VesperHome.apk` from [the latest release](https://github.com/KC900/vesper-home/releases/latest).
2. Open **Vesper Home** and pick **Open setup checklist**. Add a free [TMDB API key](https://www.themoviedb.org/settings/api) by scanning the QR code with a phone on the same Wi-Fi, pressing **Type TMDB key on TV**, or [setting up from a computer](docs/help-and-privacy.md#install-from-a-computer).
3. From the checklist, you can also set Vesper as your **Default home app**, turn on **Vesper Home button** in Accessibility, and allow **Continue watching access**. You can reopen the checklist anytime under **Settings → Backup & updates → Setup checklist** (or go straight to **Settings → Device & remote → Home screen & button**).
4. Ambient mode is off by default. If you want the UI to fade out when idle, pick a timer under **Settings → Home & ambient → Ambient mode after**.

**Good to know:**
- **Android 13+:** Android locks the sideloaded **Vesper Home button** Accessibility service by default (choosing the default launcher is a separate step). If your TV has **Wireless debugging** and Wi-Fi, you can unlock it from your phone without a PC: pick **With your phone** during setup or under **Settings → Device & remote → Home screen & button** ([how it works](docs/help-and-privacy.md#unlock-the-home-button-with-your-phone); if setup fails or you stop halfway, turn Wireless debugging off manually).
- **Fire TV:** Amazon locks the Home button, so open Vesper like a normal app from **Your Apps & Channels**. See [device help](docs/help-and-privacy.md#troubleshooting) if you run into trouble.
- **Uninstalling:** On Google TV or Android TV with Google's launcher, use **Settings → Device & remote → Uninstall Vesper** first so your stock launcher comes back cleanly. On Fire TV, uninstall it from the TV's app settings as usual.

<a id="what-works-on-each-tv"></a>
<details>
<summary><b>What works on each TV</b></summary>

<br>

| | Android TV and Shield | Google TV | Fire TV |
|---|---|---|---|
| Home, Search, Live TV, profiles, Settings | Yes | Yes | Yes, opened as an app |
| Vesper’s menus in your language | Yes | Yes | Yes |
| The Home button opens Vesper | Yes (Android 13+: unlock **Vesper Home button** once with your phone if the TV has Wireless debugging and Wi-Fi) | Yes (Android 13+: unlock **Vesper Home button** once with your phone if the TV has Wireless debugging and Wi-Fi) | No: Amazon keeps the Home button |
| Remot