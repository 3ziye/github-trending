<div align="center">

# 🐱 KuroCat

**Ultra-Lightweight Native Desktop Cat Pet · Full-State Keyboard & Mouse Overlay (macOS / Windows / Linux / UOS)**

<p>
  <a href="https://github.com/chanke17/KuroCat/releases/latest"><img src="https://img.shields.io/github/v/release/chanke17/KuroCat?style=flat-square&color=1f6feb&label=Release" alt="Latest Release"/></a>
  <a href="https://github.com/chanke17/KuroCat/releases"><img src="https://img.shields.io/github/downloads/chanke17/KuroCat/total?style=flat-square&color=2ea44f&label=Downloads" alt="Total Downloads"/></a>
  <a href="https://github.com/chanke17/KuroCat/stargazers"><img src="https://img.shields.io/github/stars/chanke17/KuroCat?style=flat-square&color=e3b341&label=Stars" alt="GitHub Stars"/></a>
  <img src="https://img.shields.io/badge/Platform-macOS%20%7C%20Windows%20%7C%20Linux%20%7C%20UOS-555555?style=flat-square" alt="Platforms"/>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/chanke17/KuroCat?style=flat-square&color=8957e5" alt="MIT License"/></a>
  <a href="https://signpath.io/"><img src="https://img.shields.io/badge/Code%20Signing-SignPath.io-0098ff?style=flat-square" alt="Code Signing by SignPath.io"/></a>
</p>

<p>
  <b>English</b> | <a href="README.zh-CN.md">简体中文</a> | <a href="README.ru.md">Русский</a> ·
  <a href="https://kurocat.cc/en/">🌐 Official Site (Live Demo)</a> ·
  <a href="https://workshop.kurocat.cc/">🎨 Skin Workshop &amp; Plaza</a> ·
  <a href="https://kurocat.cc/obs-guide/">🎥 OBS Overlay Guide</a> ·
  <a href="https://github.com/chanke17/KuroCat/releases/latest">⬇️ Download Latest</a> ·
  <a href="https://kurocat-download.app.workbuddy.host/?sharecode=JVAABIVZ7L">⚡ Mirror (faster in mainland China)</a>
</p>

<p>
  <img src="assets/demo_typing.gif" width="265" alt="Typing on keyboard"/>
  <img src="assets/demo_hunting.gif" width="265" alt="Hunting boba eyes on fast mouse movement"/>
  <img src="assets/demo_combo.gif" width="265" alt="Typing + dragging mouse + 3rd key with hind paw"/>
</p>

<sub>Native macOS (Swift + CoreGraphics + IOHIDManager) · Windows (C++17 + GDI+ + Raw Input) · Linux / UOS (C++17 + GTK3/Cairo + XInput2/evdev)</sub>

</div>

---

## 💡 Why KuroCat?

| Feature | 🐱 KuroCat | Electron / Web-based Pets |
| :--- | :--- | :--- |
| **Binary Size** | **~802 KB** (single dependency-free Windows `.exe`) | 80 MB – 150 MB+ (bundled Chromium) |
| **Resource Usage** | Native Swift / C++17, adaptive 30/20/10 fps idle throttling | Heavy background renderer process |
| **In-Game Input** | **True NKRO hardware capture**, works in DirectX / Vulkan games | Often blocked by IME, game focus, or UAC |
| **2.5D Animation** | Live2D-style spherical head tracking + hunting boba eyes + long-cat drag | Static sprite swaps |
| **Skins & AI** | Online [2.5D Skin Workshop](https://workshop.kurocat.cc/) + [AI MCP Server](mcp/README.md) | Manual image/asset editing |
| **Privacy** | **100% local in-memory processing**, zero keystroke logging | Closed-source or telemetry-heavy |

---

## ✨ Highlights

- **🎮 Full-State Input Capture for Typing & Gaming (True NKRO)**
  - **macOS**: Dual-layer `IOHIDManager` (kernel HID layer) + `CGEventTap`, unaffected by IME switching. Supports holding `WASD`, combos, standalone modifiers (`⌘ / ⇧ / ⌥ / ⌃ / Fn`), arrow keys, and `F1–F12`.
  - **Windows**: Native `Raw Input API (RIDEV_INPUTSINK)` hardware scan-code capture—tracks keystrokes and mouse micro-movements even inside DirectX/Vulkan games.
  - **Linux & UOS / Kylin**: Dual-layer `XInput2` + kernel `evdev`. **Works out of the box without `sudo` on UOS / Deepin / Ubuntu X11**; on Wayland, add your user to the `input` group.
- **🌀 2.5D Spherical Head Tracking & Hunting Boba Eyes**
  - Head, ears, eyes, and whiskers rotate with realistic 2.5D spherical perspective toward your cursor. Keyboard and mouse face the cat 180°, matching your natural left-hand keyboard / right-hand mouse posture.
  - Shake your mouse fast to trigger **Hunting Mode**: pupils dilate into huge round boba eyes with highlights, crouching low and wagging its tail faster.
- **🐾 Fun Interactive Details**
  - **3-Key Hind Paw & 4-Key Tail Press**: Hold 3 or 4 keys simultaneously and the cat lifts its hind paw or curls its tail to press the extra key!
  - **Keyboard Marquee Backlight**: A comet-like RGB chase light sweeps diagonally across the keyboard—faster and longer with more keys held (individually toggleable).
  - **Petting & Sleep**: Stroke the cat's head for cozy closed eyes `— —` and shimmer particles; leave it idle to fall asleep with floating `z`s.
  - **Click-Through & Launch at Login**: Transparent areas pass clicks through automatically; toggle **Full Click-Through** for competitive gaming, **Launch at Login**, and auto-update notifications.
- **🎨 Skins, Themes & Stats**
  - Built-in skins (Classic Black, Siamese, American Shorthair, Orange & White, Brown Mackerel Tabby) plus community `.kurocat` skins & `.kurokb` keyboards.
  - 3 keyboard themes, 6+ eye colors,