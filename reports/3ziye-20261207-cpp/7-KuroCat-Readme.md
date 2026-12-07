<p align="center">
  <img src="assets/readme/hero.svg" width="100%" alt="KuroCat — a tiny native black cat that types, mouses and games right along with you. macOS, Windows, Linux / UOS.">
</p>

<p align="center">
  <a href="https://github.com/chanke17/KuroCat/releases/latest"><img src="https://img.shields.io/github/v/release/chanke17/KuroCat?style=flat-square&color=16161A&label=Release" alt="Latest Release"/></a>
  <a href="https://github.com/chanke17/KuroCat/releases"><img src="https://img.shields.io/github/downloads/chanke17/KuroCat/total?style=flat-square&color=16161A&label=Downloads" alt="Total Downloads"/></a>
  <a href="https://github.com/chanke17/KuroCat/stargazers"><img src="https://img.shields.io/github/stars/chanke17/KuroCat?style=flat-square&color=16161A&label=Stars" alt="GitHub Stars"/></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/chanke17/KuroCat?style=flat-square&color=16161A" alt="MIT License"/></a>
  <a href="https://signpath.io/"><img src="https://img.shields.io/badge/Code%20Signing-SignPath.io-16161A?style=flat-square" alt="Code Signing by SignPath.io"/></a>
</p>

<p align="center">
  <b>English</b> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ru.md">Русский</a>
  <br/>
  <a href="https://github.com/chanke17/KuroCat/releases/latest"><b>Download</b></a> ·
  <a href="https://kurocat-download.app.workbuddy.host/?sharecode=JVAABIVZ7L">Mirror (faster in mainland China)</a> ·
  <a href="https://kurocat.cc/en/">Live demo</a> ·
  <a href="https://workshop.kurocat.cc/">Skin Workshop</a> ·
  <a href="https://kurocat.cc/obs-guide/">OBS guide</a>
</p>

<br/>

<p align="center">
  <img src="assets/demo_typing.gif" width="32%" alt="The cat types along as you press keys; pressed keys pop up as keycaps"/>
  <img src="assets/demo_hunting.gif" width="32%" alt="Shake the mouse fast and the cat enters hunting mode with big round eyes"/>
  <img src="assets/demo_combo.gif" width="32%" alt="Typing while dragging the mouse; a third key is pressed with the hind paw"/>
</p>
<p align="center"><sub><b>Typing</b> — every key you press, it presses &nbsp;·&nbsp; <b>Hunting</b> — shake the mouse for boba eyes &nbsp;·&nbsp; <b>Combo</b> — 3 keys? it uses a hind paw</sub></p>

---

KuroCat is a black cat that sits on your desktop in front of a tiny keyboard and mouse. It mirrors **what your hands are doing in real time**: keys, combos, mouse movement, even inside full-screen games. It is a native app on every platform, so it stays small, light, and private. Streamers use it as a transparent OBS overlay; everyone else just likes the company.

## Why KuroCat

| | KuroCat | Electron / web-based pets |
| :--- | :--- | :--- |
| **Size** | **~802 KB** single dependency-free Windows `.exe` | 80 MB – 150 MB+ (bundled Chromium) |
| **Resources** | Native Swift / C++17, adaptive 30/20/10 fps idle throttling | Heavy background renderer process |
| **In-game input** | **True NKRO hardware capture**, works in DirectX / Vulkan games | Often blocked by IME, game focus, or UAC |
| **Animation** | Live2D-style spherical head tracking, hunting boba eyes, long-cat drag | Static sprite swaps |
| **Skins & AI** | Online [2.5D Skin Workshop](https://workshop.kurocat.cc/) + [AI MCP Server](mcp/README.md) | Manual image / asset editing |
| **Privacy** | **100% local in-memory processing**, zero keystroke logging | Closed-source or telemetry-heavy |

## How it works

<p align="center">
  <img src="assets/readme/how-it-works.svg" width="100%" alt="On each platform KuroCat reads hardware input (IOHIDManager + CGEventTap on macOS, Raw Input on Windows, XInput2 + evdev on Linux) and draws it with a native renderer (CoreGraphics, GDI+, GTK3/Cairo) into a transparent overlay. Everything stays in local memory.">
</p>

- **macOS** — dual-layer `IOHIDManager` (kernel HID) + `CGEventTap`, unaffected by IME switching. Handles held `WASD`, combos, standalone modifiers (`⌘ ⇧ ⌥ ⌃ Fn`), arrow keys and `F1–F12`.
- **Windows** — `Raw Input API (RIDEV_INPUTSINK)` hardware scan codes, so keystrokes and mouse micro-movements still register inside DirectX / Vulkan games.
- **Linux & UOS / Kylin** — dual-layer `XInput2` + kernel `evdev`. **Works without `sudo` on UOS / Deepin / Ubuntu X11**; on Wayland, add your user to the `input` group.

## What it does

- **2.5D head tracking** — head, ears, eyes and whiskers turn toward your cursor with spherical perspective. Keyboard and mouse face the cat, matching a left-hand-keyboard / right-hand-mouse posture.
- **Hunting mode** — shake the mouse fast: pupils dilate into big round boba eyes, the cat crouches and its tail wags faster.
- **Hind paw & tail** — hold 3 keys and it lifts a hind paw to press the extra one; hold 4 and the tail joins in.
- **Keyboard marquee** — a comet-like RGB chase light sweeps across the keyboard, faster and longer with more keys held (toggleable).
- **Mechanical keyboard** — 3D keycaps whose tops sink when pressed, plus optional switch sounds (Linear / Tactile