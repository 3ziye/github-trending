<p align="center"><img src="assets/logo.svg" alt="WinRust" width="140"></p>

<h1 align="center">WinRust</h1>

<p align="center"><b>Your Windows, minus the bloat.</b><br>The taskbar, File Explorer, file search and Task Manager rebuilt in Rust: native, tiny and fast.</p>

<p align="center">
  <a href="https://github.com/Lemxy/WinRust/releases/latest"><img src="https://img.shields.io/github/v/release/Lemxy/WinRust?style=for-the-badge&logo=github&label=release&color=B7410E" alt="Latest release"></a>
  <a href="https://github.com/Lemxy/WinRust/releases"><img src="https://img.shields.io/github/downloads/Lemxy/WinRust/total?style=for-the-badge&label=downloads&color=0078D4" alt="Downloads"></a>
  <a href="https://github.com/Lemxy/WinRust/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/Lemxy/WinRust/build.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=build" alt="Build"></a>
  <a href="https://discord.gg/5H4r7kBsxP"><img src="https://img.shields.io/badge/Discord-join-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4?style=flat-square" alt="Windows 10 | 11 x64">
  <img src="https://img.shields.io/badge/made%20with-Rust-B7410E?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/no-.NET%20%C2%B7%20Electron-6E5494?style=flat-square" alt="No .NET, no Electron">
  <img src="https://img.shields.io/badge/license-MIT%20%7C%20Apache--2.0-555?style=flat-square" alt="License">
  <a href="https://github.com/Lemxy/WinRust/stargazers"><img src="https://img.shields.io/github/stars/Lemxy/WinRust?style=flat-square&logo=github&color=E3B341" alt="Stars"></a>
</p>

<p align="center">
  <a href="https://github.com/Lemxy/WinRust/releases/latest"><b>⬇ Download WinRust.exe</b></a> ·
  <a href="#install">Install</a> ·
  <a href="#what-gets-installed">What's inside</a> ·
  <a href="#community">Community</a> ·
  <a href="https://discord.gg/5H4r7kBsxP">Discord</a>
</p>

<p align="center">English | <a href="README.ru.md">Русский</a> | <a href="README.ja.md">日本語</a> | <a href="README.pt-BR.md">Português (Brasil)</a> | <a href="README.zh.md">简体中文</a></p>

![The WinRust bar with its settings menu, Ruby theme](docs/screenshots/taskbar.webp)

> [!WARNING]
> **Read this first.** WinRust turns off Windows Search, hides the taskbar and can turn off Explorer as the shell. The exe is not code-signed, so SmartScreen will warn you. A restore point is created before install, but try it on a spare machine or a VM first.

## Why WinRust

<table>
<tr>
<td width="33%" valign="top">⚡ <b>Fast</b><br>A folder window opens in 60 ms instead of 420 ms, a search over the whole C: drive takes 45 ms (<a href="#benchmark">measurements</a>).</td>
<td width="33%" valign="top">🪶 <b>Light</b><br>The whole shell takes 46 MB of memory, explorer.exe took 366 MB.</td>
<td width="33%" valign="top">🦀 <b>Native</b><br>Small Win32 programs: no .NET, no Electron.</td>
</tr>
<tr>
<td width="33%" valign="top">↩️ <b>Reversible</b><br>Every value is saved before it is changed and put back on uninstall. One button removes everything.</td>
<td width="33%" valign="top">🎨 <b>Yours</b><br>Eight styles (Ruby, Terminal, Floating dock, Windows 98 and more), any colour, the bar on any edge, English, Русский, 日本語 or Português.</td>
<td width="33%" valign="top">💬 <b>Together</b><br>Help, ideas and setups in English and Russian on <a href="https://discord.gg/5H4r7kBsxP">Discord</a>.</td>
</tr>
</table>

## See it

| Run (Win+R) | File manager |
|---|---|
| ![Run box with recent commands](docs/screenshots/run.webp) | ![rust-explorer, Ruby theme](docs/screenshots/explorer.webp) |

**Task Manager** (Russian UI)

![Task Manager](docs/screenshots/task-manager.webp)

## Install

1. Download `WinRust.exe` from the [latest release](https://github.com/Lemxy/WinRust/releases/latest) (Windows 10/11, x64).
2. Run it as administrator.
3. Pick **Express (recommended)** and press **Install**: search, Task Manager, the bar, Settings, disk analysis and the photo viewer, nothing removed and Explorer left in place. Or pick **Custom (advanced)** to tick the components yourself, including `rust-explorer` (replaces the Windows Explorer shell; also the **Replace Explorer** switch behind the gear on the topbar row) and the extras. They are installed in the right order; one that fails or is skipped does not stop the others, and the last page lists each component with its result.

**Try first:** with nothing installed, the first page has **Try for 15 minutes without installing**: the bar, Start and quick settings run from a temporary folder, then close and the Windows taskbar comes back. Nothing is installed.

Windows Search is optional: on a stripped Windows (for example a debloated LTSC image without the Windows Search service) that step is skipped with a warning instead of failing