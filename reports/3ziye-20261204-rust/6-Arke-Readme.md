<p align="center"><img src="crates/app/assets/brand/arke.svg" width="96" alt="Arke logo"></p>

<h1 align="center">Arke</h1>

<p align="center"><b>A file explorer for Windows that never freezes.</b><br>
GPU-rendered, written in Rust, one small exe.</p>

<p align="center">
  <a href="https://github.com/Koimsurai/Arke/releases"><img src="https://img.shields.io/github/v/release/Koimsurai/Arke?label=download" alt="Latest release"></a>
  <a href="https://github.com/Koimsurai/Arke/actions/workflows/ci.yml"><img src="https://github.com/Koimsurai/Arke/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4" alt="Windows 10 and 11">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-blue" alt="AGPL-3.0"></a>
</p>

<p align="center"><b>English</b> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a></p>

<p align="center"><img src=".github/assets/preview.png" alt="Arke showing a folder with the preview pane open"></p>

## Why Arke

**It stays responsive.** Listing, sorting, thumbnails, folder sizes, search and file operations
all run off the UI thread. An unreachable network share or a folder with 100,000 files doesn't
stop you from scrolling, typing or switching tabs.

**It finds anything, instantly.** Arke keeps a file name index of your local drives. With the
optional background service it reads the NTFS master file table directly, indexing millions of
files in seconds, and follows the change journal so the index is current the moment you open it.

**File operations don't keep you waiting.** A folder of 20,000 files goes to the Recycle Bin in
0.2 s instead of 47 s in File Explorer, and restores as usual. Copies and moves show their progress,
queue up on the same drive, can be paused, and can be undone.

**It's built for working in many folders at once.** Tabs live in a vertical sidebar, can be
pinned and saved as named workspaces. Any tab splits into two panes that browse in sync or compare
their contents, and dragging a file onto a tab, a favorite or a path segment drops it right
there.

**It's safe with your system.** Arke has no telemetry. Apart from the optional search service, which
Windows registers when you install it, Arke writes to the registry only if you turn on
"Open folders in Arke": then it registers itself as the folder handler for your Windows account
(under `HKEY_CURRENT_USER\Software\Classes` only), and turning the setting off puts everything back.
Shell extensions from other programs run in a separate process, so a buggy one can't take Arke down.

If Arke is useful to you, a ⭐ on GitHub helps other people find it.

Arke was featured in [Ruan Yifeng's tech weekly #420](https://www.ruanyifeng.com/blog/2026/11/weekly-issue-420.html) and is listed in [awesome-rust](https://github.com/rust-unofficial/awesome-rust), [awesome-gpui](https://github.com/zed-industries/awesome-gpui) and on AlternativeTo.

<p><a href="https://alternativeto.net/software/arke/about/?utm_source=badge&utm_medium=referral"><img src="https://alternativeto.net/static/badges/badge-compact-color.svg" alt="Arke on AlternativeTo" height="40"></a></p>

## Features

<table>
  <tr>
    <td width="50%"><img src=".github/assets/split-view.png" alt="A tab split into two panes, details on the left and icons on the right"></td>
    <td width="50%"><img src=".github/assets/context-menu.png" alt="Arke's context menu"></td>
  </tr>
  <tr>
    <td>Split any tab into two panes that browse in sync or compare their contents.</td>
    <td>A fast context menu of its own, with the full Windows menu one click away.</td>
  </tr>
  <tr>
    <td width="50%"><img src=".github/assets/quick-look.png" alt="Quick Look showing a Markdown file"></td>
    <td width="50%"><img src=".github/assets/properties.png" alt="Arke's Properties window for a folder"></td>
  </tr>
  <tr>
    <td>Quick Look (Space) shows Markdown the way GitHub does, and images, PDF, Office files and code.</td>
    <td>A Properties window of its own (Alt+Enter) that shows where a folder's space goes.</td>
  </tr>
  <tr>
    <td width="50%"><img src=".github/assets/icons-light.png" alt="Icons view in the light theme"></td>
    <td width="50%"><img src=".github/assets/themes.png" alt="Theme and accent color settings"></td>
  </tr>
  <tr>
    <td>Details, icons and columns views, with a preview pane for most kinds of files.</td>
    <td>Light, dark and dark gray themes, accent colors, and a background tint or image.</td>
  </tr>
</table>

**Browse**
- Details, icons (any size up to 256 px, Ctrl+mouse wheel) and columns views. In Details, folders
  can expand in place, and you can sort by several columns, reorder columns and show link targets.
  Items can be grouped, and a click on a group's header collapses it.
- Each folder remembers