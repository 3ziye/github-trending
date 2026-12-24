<p align="center">
  <img src="docs/banner.png" alt="Polaris" width="100%">
</p>

<h1 align="center">Polaris</h1>

<p align="center"><b>The Fortnite companion that reads your game.</b><br>
Live item shop, every cosmetic, the island datamined from your own install, sprites, Infinite, patch notes down to the numbers, and your Epic locker lit up across all of it.</p>

<p align="center">
  <a href="https://github.com/seek0999v2/Polaris/releases/latest/download/Polaris-Setup.exe"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-Polaris--Setup.exe-2cc9e8?style=for-the-badge&logo=windows&logoColor=white&labelColor=0b0e17"></a>
</p>

<p align="center">
  <a href="https://github.com/seek0999v2/Polaris/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/seek0999v2/Polaris?style=flat-square&color=8b5cf6&labelColor=0b0e17"></a>
  <a href="https://github.com/seek0999v2/Polaris/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/seek0999v2/Polaris/total?style=flat-square&color=3fe3c5&labelColor=0b0e17"></a>
  <img alt="No sign-in needed" src="https://img.shields.io/badge/sign--in-not%20needed-b6ff4d?style=flat-square&labelColor=0b0e17">
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-7df9ff?style=flat-square&labelColor=0b0e17">
  <a href="https://github.com/seek0999v2/Polaris/actions/workflows/codeql.yml"><img alt="CodeQL" src="https://img.shields.io/github/actions/workflow/status/seek0999v2/Polaris/codeql.yml?branch=main&label=CodeQL&style=flat-square&labelColor=0b0e17"></a>
  <a href="https://github.com/seek0999v2/Polaris/attestations"><img alt="Build provenance" src="https://img.shields.io/badge/build-GitHub%20Actions%20%2B%20provenance-2cc9e8?style=flat-square&logo=githubactions&logoColor=white&labelColor=0b0e17"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-Polaris%201.0-9aa3c7?style=flat-square&labelColor=0b0e17"></a>
</p>

<p align="center"><a href="https://fortnite.polaris.fm/">Website</a> · <a href="#is-it-safe">Is it safe?</a> · <a href="SECURITY.md">Security</a> · <a href="PRIVACY.md">Privacy</a></p>

<br>

Polaris is a free desktop app for Windows. Install it, point it at Fortnite once, and it does the rest: it reads the map, sprite, Infinite and update data straight out of the game files on your PC, pulls the live shop and cosmetics from the web, and re-reads the game on its own after every patch and hotfix. No ads, nothing for sale, no tracking.

**No sign-in needed.** The map, shop, cosmetics, sprites, Infinite and patch changes all work without an account, a login or an email address. Connecting your Epic account is optional and only adds your own locker.

<br>

## Is it safe?

An app that can connect to your Epic account should prove itself, so you don't have to take anyone's word for it:

- **Built in the open.** Every installer is built by [GitHub Actions](.github/workflows/release.yml) from the code in this repository, never on a personal PC. GitHub signs a provenance record tying the exe to the exact commit: `gh attestation verify Polaris-Setup.exe --repo seek0999v2/Polaris`.
- **Checksummed.** Every release lists the SHA-256 of the installer. The app's own updater refuses any download that doesn't match it.
- **No sign-in needed, and your password never reaches Polaris.** Connecting Epic is optional. If you do, you sign in on Epic's own website. Polaris gets a read-only sign-in for this PC, encrypted by Windows, and Disconnect revokes it.
- **Never touches the running game.** No injection, no memory reading. Game files are read from disk only, at the lowest priority while Fortnite is open (best from the lobby, and the automatic update waits out a match).
- **No telemetry.** [PRIVACY.md](PRIVACY.md) lists every server Polaris talks to and why. [SECURITY.md](SECURITY.md) lists everything it changes on your PC, and how to report a problem.

CodeQL scans the code on every change, and Dependabot keeps the dependencies current.

<br>

## What you get

<table>
<tr>
<td width="50%" valign="top">

### The island, datamined
Every chest, vault, NPC, boss, vehicle, sprite chest, ammo box, campfire and zipline, read from the installed game files and drawn with the in-game icons. Guaranteed spawns are solid, chance spawns are dashed with their real odds. Layer presets, deep zoom, measuring, pins, keyboard shortcuts.

</td>
<td width="50%" valign="top">

### Sprites, tracked
Every extractable sprite and variant with its perk, per-level scaling, summon cost, chest odds and this season's unvault schedule. Click a variant once when you have it and twice when it is mastered; connect your Epic account and your mastered sprites fill in on their own.

</td>
</tr>
<tr>
<td colspan="2"><img src="docs/screens/map.png" alt="The map page" width="100%"></td>
</tr>
<tr>
<td width="50%" valign="top">

### Item Shop
Today's shop grouped like in-game: countdown, new an