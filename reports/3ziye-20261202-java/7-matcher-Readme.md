<p align="center">
  <img src="docs/gallery/v1.2.2/00-matcher-banner.jpg" alt="Matcher — Liquid Glass Android TV Launcher" width="760" />
</p>

# Matcher — Liquid Glass Android TV / Google TV Experience

**Matcher** is an ad-free, Apple tvOS 26–inspired Liquid Glass launcher, modular add-on suite, and automated deployment kit for **Android TV / Google TV** (Android 13/14+, built on top of [CleanYourTV](https://github.com/Gathin23/cleanyourtv)).

Designed to run smoothly even on 2 GB RAM streaming boxes (reference device: **Xiaomi TV Box S 3rd Gen**, `MiTV-AFMU0`, Android 14 / SDK 34), Matcher turns Google TV into a fast, clutter-free living-room interface with optical Liquid Glass refraction, system-wide overlays, smart-home controls, and zero sponsored home-screen ads.

> **Documentation hub:**
> - **Incremental Updates (Users & AI Agents — Skip Debloat!):** [`UPDATE.md`](UPDATE.md) & [`CHANGELOG.md`](CHANGELOG.md)
> - **Visual Gallery (`v1.2.2` — 7 Liquid Clear shots + `v1.1.2` + 43 `v1.1.1` full-UI shots):** [`docs/GALLERY.md`](docs/GALLERY.md)
> - **Users (Czech guide):** [`docs/README-cs.md`](docs/README-cs.md)
> - **Contributors & Translators:** [`CONTRIBUTING.md`](CONTRIBUTING.md)
> - **AI Coding Agents:** [`AGENTS.md`](AGENTS.md) and [`SKILL.md`](SKILL.md)

---

## Visual Showcase (`v1.2.2` — *Liquid Clear* & New UI)

[![Gallery Release](https://img.shields.io/badge/Gallery-v1.2.2_(54_Screenshots)-38BDF8?style=flat-square)](docs/GALLERY.md)

| New in `v1.2.2` — *Liquid Clear* Home, Dock & Right-Aligned Dots | New in `v1.2.2` — *Liquid Clear* Open Folder Over Sharp Home |
|---|---|
| ![Liquid Clear Home Screen](docs/gallery/v1.2.2/01-home-liquid-clear.jpg) | ![Liquid Clear Folder Modal](docs/gallery/v1.2.2/02-folder-liquid-clear.jpg) |

| New in `v1.2.2` — *Liquid Clear* Control Center & Media Player | New in `v1.2.2` — 7-Style Glass Picker (Nested Crystal Over Settings) |
|---|---|
| ![Liquid Clear Control Center](docs/gallery/v1.2.2/03-control-center-liquid-clear.jpg) | ![7-Style Glass Picker](docs/gallery/v1.2.2/07-glass-style-picker.jpg) |

| New in `v1.2.2` — Clean Recents Switcher (Add-ons Filtered) | 4K Aerial Ambient Screensaver |
|---|---|
| ![Clean Recents Switcher](docs/gallery/v1.2.2/04-recents-clean.jpg) | ![Ambient Aerial Screensaver](docs/gallery/v1.1.1/20-ambient-aerial-screensaver.jpg) |

👉 **[Explore the full `v1.2.2` Photo Gallery (all 54 screens, submenus, quick bars & add-ons) → `docs/GALLERY.md`](docs/GALLERY.md)**

---

## Highlights & Features

### 1. Real-Time Liquid Glass 2.0, 7-Style Glass Material System & 60 FPS Engine
- **7-Preset Glass Material Design System (`v1.2.0` – `v1.2.2`):** Switch live in *Launcher Settings → Glass style* between **Frosted Tonal**, **Pure Black (OLED)**, **Frost White** (full light-glass inversion with dark graphite text, dark icons & dark Fresnel focus ring), **Clear Crystal**, **Liquid Clear** *(new in `v1.2.2` — full-surface crystal glass with 4-tap RGSS optical transparency on Dock & pills, softer blur balance, and curved edge refraction across every modal & add-on)*, **Chromatic Tint (Material You)**, and **Auto (Day / Night)** — synchronized live across Home, Dock, top circular pills, all overlays/menus, and all 8 modular add-ons (`GlassKit`), with live **Dock bar opacity (`30%–100%`)**, **3-mode Dock ambient glow** (*Full / Glow only / Off* controlling both radial glow and blurred tile/folder artwork wash), and **theme UI fonts** (`outfit` / `manrope` / `system`).
- **4-Layer Optical Refraction & Locked 60 FPS Dock (`v1.2.0` + `v1.2.1`):** Custom Android 13/14 AGSL `RuntimeShader` (`ExpressiveGlass`) renders curved meniscus refraction with 5-tap corner-weighted RGB prism dispersion, dark-TV highlight protection, and directional Fresnel speculars across all 4 tiers: Wallpaper/HeroArt (Layer 0) → Hardware-cached `DockBackdropView` + dedicated `DockTintOverlayView` (`420 ms` cubic S-curve color glides & scroll-clipped `TopFade` sync), Top Pills & Clock (Layer 1) → Modals, Overlays & Add-ons (Layer 2) → Nested Context Menus & Pickers (Layer 3 via `nestedRefraction`). Asynchronous `O(W·H)` `HeroArt` blur + `LAYER_TYPE_HARDWARE` Dock caching keep D-pad focus glides locked at **60 FPS (0.00% jank)** on 2 GB RAM Mali-G31 TV boxes.
- **Optional Sharp Home Mode, Nested Menu Blur Toggle & Global Liquid Glass Optics (`v1.1.2` + `v1.2.1`):** Toggle **Home backdrop blur** off in *Launcher Settings* to keep Home 100% razor-sharp (0% dim), and independently toggle **Nested menu blur** (`nested_menu_blur`) to keep parent modals 100% sharp behind Layer-3 context menus and sub-dialogs. Floating panels and nested popups automatically engage **GPU `RenderNode`-cached opaque frosted interior blur** (`uInteriorFill = 1.0f` — locked 60 FPS, zero bleed-through) paired with **untouched crisp `960×540` / `640×360` optical rim refraction** across modals, Dock, top-right pills, beveled clock, and all 8 glass add-ons. The renamed **Liquid Glass optics** toggle now ap