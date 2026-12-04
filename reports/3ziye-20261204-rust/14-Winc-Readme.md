<p align="center">
  <img src="./crates/winc-app/assets/icon.svg" alt="winc" width="128" />
</p>

<h1 align="center">Winc</h1>

<p align="center">
  A lighter, faster, more comfortable desktop editor.
</p>

<p align="center">
  English | <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="https://winc.si"><img alt="Website" src="https://img.shields.io/badge/Website-winc.si-black" /></a>
  <a href="https://winc.si/sponsor"><img alt="Sponsor" src="https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa" /></a>
  <a href="./LICENSE"><img alt="License" src="https://img.shields.io/badge/License-GPL--3.0--or--later-blue" /></a>
  <a href="https://github.com/DEEIX-AI/cpui"><img alt="Built with CPUI" src="https://img.shields.io/badge/Built%20with-CPUI-6e40c9" /></a>
  <img alt="Rust" src="https://img.shields.io/badge/Rust-2024-b7410e" />
  <img alt="Platforms" src="https://img.shields.io/badge/Platforms-macOS%20%7C%20Linux%20%7C%20Windows-555" />
</p>

<p align="center">
  <a href="https://winc.si/downloads"><img alt="Download Winc" src="./.github/assets/download-en.svg" /></a>
</p>

## Overview

winc is a desktop editor built with Rust and [CPUI](https://github.com/DEEIX-AI/cpui), our own UI toolkit. It starts in about a tenth of a second, stays light with large files open, and responds to every keystroke and scroll at once.

Winc is pronounced /wɪŋk/, like *wink*. 

A blink takes 100–400 ms; Winc goes from a cold start to its first frame in 95 ms, ready in the wink of an eye.

| Measure | Result |
| --- | --- |
| Cold start to first frame | 95 ms |
| Memory with a 100 MB file open | 35 MB |
| Opening a 3.9 GB file with 41 million lines | 154 ms |
| Keystroke to frame | 1.0 ms |
| Frame time while scrolling | 0.6 ms |

Measured on macOS; results vary with hardware and system load.

## Features

| Area | Capabilities |
| --- | --- |
| Editing | Multiple cursors, find and replace, split panes, native input methods, smooth scrolling in gigabyte-sized files, and a Vim mode that also works in previews, the file tree, and Git logs |
| Syntax | Highlighting for common programming, markup, data, and configuration languages, with lightweight go-to-definition and find usages that need no language server |
| Formatting | Whole-file formatting through rustfmt, Prettier, Black, Ruff, gofmt, and other external tools |
| Preview | Markdown with math and Mermaid diagrams, images, SVG, PDF and LaTeX (macOS and Windows), Word documents, and spreadsheets, with the source one click away |
| Git | Side-by-side diffs with word-level highlights, all uncommitted changes in one tab, staging by hunk, committing selected lines, push, a commit graph, and blame |
| Project | A file tree, quick open, and project search that follows `.gitignore`, in the sidebar or a dialog, with results as a list or a tree |
| Terminal | An integrated terminal with split panes and tab groups that loads project Python environments automatically; save run configurations in `.winc/run.json`, or run the current Python or shell script in the terminal |
| Remote | Experimental SSH remote: edit, search, format, use Git, and open terminals in folders on Linux, macOS and Windows hosts; on Windows, open folders in WSL distributions |
| Interface | Sixteen built-in light and dark themes, your own themes from JSON files, and a complete interface in English and Simplified Chinese |
| Modules | Git, the terminal, and SSH remote can each be turned off; the start page sets up appearance, theme, language, and modules on first launch |
| Updates | Signed in-app updates on all three platforms, with the release notes shown after each update |

On touchscreens, tap to press buttons and place the caret, double-tap to select a word, swipe to scroll, drag scrollbars and dividers, and hold for 500 ms to open the context menu. On Windows, the title bar and window edges also respond to touch, with the same snapping as the mouse.

Image, SVG, and PDF previews zoom with Ctrl (⌘ on macOS) and the wheel, a pinch, or Ctrl/⌘ with `+`, `-`, and `0`, keeping the point under the pointer in place. Scroll or drag to pan, and double-click to fit the window again.

## Platforms

| Platform | Requirements | Package |
| --- | --- | --- |
| macOS | macOS 11 or later, Apple silicon or Intel | Disk image |
| Linux | x86_64 or ARM64, glibc 2.28 or later, X11 or Wayland | AppImage, deb, rpm, Arch repository |
| Windows | Windows 10 1809 or later, x86_64 or ARM64 | NSIS, MSI, portable ZIP, winget, Scoop |

Download winc from [winc.si](https://winc.si/downloads); every version is on [GitHub Releases](https://github.com/DEEIX-AI/Winc/releases). winc is developed and tested mainly on macOS.

On Windows, winc is also available through winget and Scoop. winget installs update in the app; Scoop installs update with `scoop update winc`.

```powershell
winget install DEEIX-AI.Winc
scoop bucket add extras; scoop install extras/winc
```

On Arch Linux and Arch-based distributions such as CachyOS and