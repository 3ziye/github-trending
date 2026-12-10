<div align="center">

<img src="assets/logo.svg" width="96" height="96" alt="Obsidian Prism Logo" />

# Obsidian Prism

**A native optical UI suite for Google Antigravity**

**English (Current)** | [简体中文](./docs/README.zh-CN.md)

Four dark & daylight themes · Right-hand Prism Dock · 2D Flat Periodic Model Picker (default) & Optional 3D DLC · 512K context vial · Reasoning effort slider · Pixel companions · Static / Live Video & Scene Wallpaper · Optional Chat Mode

[**Roadmap & Channel Registry**](./docs/ROADMAP.md) · [**Host Compatibility Matrix**](./docs/host-compat/matrix.md) · [**Changelog**](./CHANGELOG.md) · [**Releases**](https://github.com/RMvdesi/obsidian-prism/releases) · [**Discussions**](https://github.com/RMvdesi/obsidian-prism/discussions) · [**Issues**](https://github.com/RMvdesi/obsidian-prism/issues)

<p>
  <a href="https://github.com/RMvdesi/obsidian-prism/releases"><img src="https://img.shields.io/github/v/release/RMvdesi/obsidian-prism?style=flat-square&color=3186ff&label=Release" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Version-1.0.9-0f172a?style=flat-square" alt="Version 1.0.9" />
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20Universal%20%7C%20Linux-1e293b?style=flat-square" alt="Platform" />
  <a href="https://github.com/RMvdesi/obsidian-prism/actions"><img src="https://img.shields.io/github/actions/workflow/status/RMvdesi/obsidian-prism/ci.yml?branch=main&style=flat-square&label=CI" alt="CI Status" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0-2563eb?style=flat-square" alt="License: GPL-3.0" /></a>
  <a href="./NOTICE"><img src="https://img.shields.io/badge/Attribution-Required%20(NOTICE)-8b5cf6?style=flat-square" alt="Attribution Required" /></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/hero-dark.webp" />
  <source media="(prefers-color-scheme: light)" srcset="assets/screenshots/hero-light.webp" />
  <img src="assets/screenshots/hero-dark.webp" width="100%" alt="Obsidian Prism v1.0.9 showcase" />
</picture>

<sub>Footage is rendered frame by frame by an offline stage that runs this repository's front-end source directly. All workspaces and conversations shown are fictional.</sub>

</div>

> **Non-Affiliation & Trademark Disclaimer**
>
> **Obsidian Prism is an independent open-source project and is not affiliated with or endorsed by Google LLC.**
> References to “Antigravity” and “Google” are strictly for compatibility and descriptive purposes.

---

## Highlights

- **Four themes, one click**: **Obsidian Dark** and **Warm Charcoal**, plus refined **Daylight Crystal** and **Warm Alabaster** porcelain surfaces — with automatic light/dark following, `external` host palette passthrough, and unified Smoked Obsidian faceted surfaces.
- **Unified Right-Hand Prism Dock (`Ch20`) & 2D/3D Periodic Picker (`Ch8`)**: A hideable Shadow DOM workbench (`380–560px` drag-resizable, `Alt+Shift+P` toggle, shortcuts `1–6`) organized into **3 core tabs** (*Appearance*, *Workspace*, *System*) and **3 hideable modules** (*Wallpaper*, *Mascot*, *AI*) with 6s Undo toast, plus compatibility access from Antigravity's native Settings panel. `Ch8` defaults to the pure-DOM **2D Flat Periodic Model Picker** (-80%+ payload, `~160 KB vs ~831 KB`, `0` resident WebGL2/AudioContext/`rAF`) and loads **3D Keyboard Mode** on demand via the installable `periodic-keyboard-3d` Official DLC.
- **Zero-Stall Telemetry & Dual-Window Quota (`Antigravity v2.39.0` Ready)**: A living 512K context vial opens a breakdown popover with paired 5-hour + weekly quota forecasts (`core.cloudCodeService` fiber discovery on `v2.39.0`), live `routedModel` & gray-route indicator (`⚡`), clickable Latest/Avg cache hit rate toggle, `/btw` prefix slicing, direct `daemon/*.json` + OS PID-port verified discovery, and zero-stall `PeekContextState` trajectory alignment.
- **Reasoning effort at your fingertips**: A starfield slider lives inside the model menu; selecting Orchestrator transforms it into a light-refracting cut-crystal bar and reflects the active invoked sub-model on the keycap.
- **Pre-paint 0ms thinking & title translation**: Eliminate English FOUC via pre-paint `thought-fast-cache` microtask hydration; translate chain-of-thought (**Immersive** or **Stacked Bilingual**) with **1-Click Diagnose**, OS proxy auto-detection + manual HTTP/SOCKS5 & Fake-IP auto-mode support, custom relay URL preservation, and optional tool-summary & session-title translation.
- **300Hz Zero-Degradation Performance & Focus/Scroll Ergonomics**: True Class-A engineering — keeps frosted glass (`backdrop-filter`) and smooth GPU animations intact while eliminating runtime `:is()` universal rules (`230 → 0`), interactive layout thrashing (`92.7 → 300.0 fps` mouse sweep), and idle GPU drain (`0fps` deep sleep with subtle foreground `conv-aura` motion in `balanced`/`quality`), plus `strictInputFocus` anti-steal protection and Wind