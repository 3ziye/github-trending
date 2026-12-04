<p align="center">
  <b>English</b> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.zh-TW.md">繁體中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.ru.md">Русский</a> ·
  <a href="README.tr.md">Türkçe</a>
</p>

<img alt="rustyfiles: a file manager for Windows and macOS that never freezes. Written in Rust. Drawn as a rustyfiles window on a folder of 100,000 files, opened in 105 ms" src="docs/readme/cover.png" width="100%">

<p align="center">
  <b>A file manager that never waits on the disk.</b><br>
  Tabs, dual panes, archives that open like folders and a preview on <kbd>Space</kbd>.<br>
  Written from scratch in Rust, for Windows and now macOS.
</p>

<p align="center">
  <a href="https://github.com/gelenmedya/rustyfiles/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/gelenmedya/rustyfiles?label=download&labelColor=232326&color=ff6a1a"></a>
  <a href="https://github.com/gelenmedya/rustyfiles/releases"><img alt="Downloads" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fgelenmedya%2Frustyfiles%2Fbadges%2Fdownloads.json"></a>
  <img alt="Windows 11, x64 and ARM64" src="https://img.shields.io/badge/Windows_11-x64_%7C_ARM64-3d3d44?labelColor=232326">
  <img alt="macOS 26 on Apple silicon and Intel, beta" src="https://img.shields.io/badge/macOS_26-Apple_silicon_and_Intel_(beta)-3d3d44?labelColor=232326">
  <a href="https://github.com/gelenmedya/rustyfiles/releases/latest"><img alt="Every release is scanned on VirusTotal: the reports are linked at the end of its notes" src="https://img.shields.io/badge/VirusTotal-every_release_scanned-3d3d44?labelColor=232326"></a>
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-3d3d44?labelColor=232326"></a>
</p>

<p align="center">
  <a href="https://github.com/gelenmedya/rustyfiles/releases/latest/download/rustyfiles-win-Setup.exe"><img alt="Download for Windows" src="https://img.shields.io/badge/Download_for_Windows-FF6A1A?style=for-the-badge&logo=windows11&logoColor=white"></a>
  <a href="https://github.com/gelenmedya/rustyfiles/releases/latest/download/rustyfiles-mac.dmg"><img alt="Download for macOS (beta)" src="https://img.shields.io/badge/Download_for_macOS_(beta)-232326?style=for-the-badge&logo=apple&logoColor=white"></a>
  <br>
  <a href="https://rustyfiles.com"><img alt="Website" src="https://img.shields.io/badge/rustyfiles.com-232326?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://discord.gg/K2banZ36zJ"><img alt="Join the Discord" src="https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white"></a>
  <a href="https://github.com/sponsors/gelenmedya"><img alt="Sponsor on GitHub" src="https://img.shields.io/badge/Sponsor-EA4AAA?style=flat-square&logo=githubsponsors&logoColor=white"></a>
  <a href="https://www.buymeacoffee.com/ozerguzel"><img alt="Buy me a coffee" src="https://img.shields.io/badge/Buy_me_a_coffee-FFDD00?style=flat-square&logo=buymeacoffee&logoColor=black"></a>
  <br>
  <sub>Made by one person. If rustyfiles becomes your everyday file manager, please consider supporting it.</sub>
</p>

<table>
  <tr>
    <td width="33%" valign="top">
      <b>Never waits on the disk</b><br>
      Listing, icons, thumbnails, the context menu and every copy run off the window's thread.
      A slow network share or a folder of 100,000 files can't freeze it.
    </td>
    <td width="33%" valign="top">
      <b>Explorer's work, done faster</b><br>
      Tabs, dual panes, archives as folders, a name index for instant search, bulk rename, undo,
      and its own copy engine: 17 times faster than File Explorer on small files.
    </td>
    <td width="33%" valign="top">
      <b>Free and yours</b><br>
      No account, no ads, nothing sent anywhere. MIT licensed, every line here to read.
      Updates install quietly in the background.
    </td>
  </tr>
</table>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/projects-dark.png">
  <img alt="rustyfiles showing a Projects folder in details view, with tabs, a breadcrumb bar and pinned folders in the sidebar; the window is glass over the desktop's wallpaper" src="docs/readme/projects-light.png" width="100%">
</picture>

<sub>Windows, with the experimental HyperGlass backdrop (Settings › Appearance). The default is Mica, as in Explorer.</sub>

## How fast

<img alt="Opening folders: rustyfiles against File Explorer, Files, Arke and Sigma" src="docs/readme/compare-speed.png" width="100%">

A folder of 100,000 files opens in 105 ms while rustyfiles runs in the background (Settings › Advanced), and in 211 ms from a
cold start of the app;
File Explorer takes 1.15 s. The numbers come from the speed test built into the app, Settings › Speed test, s