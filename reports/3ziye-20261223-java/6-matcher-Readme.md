<p align="center">
  <img src="docs/gallery/v1.2.2/00-matcher-banner.jpg" alt="Matcher — Liquid Glass Android TV Launcher" width="760" />
</p>

# Matcher — Liquid Glass Android TV / Google TV Experience

**Matcher** is an ad-free, Apple tvOS 26–inspired Liquid Glass launcher, modular add-on suite, and automated deployment kit for **Android TV / Google TV** (Android 13/14+, built on top of [CleanYourTV](https://github.com/Gathin23/cleanyourtv)).

Designed to run smoothly even on 2 GB RAM streaming boxes (reference device: **Xiaomi TV Box S 3rd Gen**, `MiTV-AFMU0`, Android 14 / SDK 34), Matcher turns Google TV into a fast, clutter-free living-room interface with optical Liquid Glass refraction, system-wide overlays, smart-home controls, and zero sponsored home-screen ads.

> **Documentation hub:**
> - **Incremental Updates (Users & AI Agents — Skip Debloat!):** [`UPDATE.md`](UPDATE.md) & [`CHANGELOG.md`](CHANGELOG.md)
> - **Amazon Fire TV (experimental, redirect-only):** [`docs/amazon-fire-tv.md`](docs/amazon-fire-tv.md)
> - **Visual Gallery (`v1.3.5` — Live 4K Aerial *Liquid Clear*, 2-Row Top Pills, `3×2` Control Center, Discover & Radio + `v1.2.5` + `v1.2.2` + `v1.1.2` + 43 `v1.1.1` shots):** [`docs/GALLERY.md`](docs/GALLERY.md)
> - **Users (Czech guide):** [`docs/README-cs.md`](docs/README-cs.md)
> - **Contributors & Translators:** [`CONTRIBUTING.md`](CONTRIBUTING.md)
> - **AI Coding Agents:** [`AGENTS.md`](AGENTS.md) and [`SKILL.md`](SKILL.md)

---

## Visual Showcase (`v1.3.5` — Live 4K Aerial *Liquid Clear*, 2-Row Top Pills, `3×2` Control Center & Radio)

[![Gallery Release](https://img.shields.io/badge/Gallery-v1.3.5_(67_Screenshots)-38BDF8?style=flat-square)](docs/GALLERY.md)

| New in `v1.3.5` — Live 4K Aerial Home, 2-Row Pills & Spinning Vinyl | New in `v1.3.5` — `3×2` Control Center Over Live 4K Aerial |
|---|---|
| ![v1.3.5 Home Screen](docs/gallery/v1.3.5/01-home-aerial-2row-pills.jpg) | ![v1.3.5 Control Center](docs/gallery/v1.3.5/05-control-center-3x2-header.jpg) |

| New in `v1.3.5` — Discover & Watch Next (Ad-Free Trending) | New in `v1.3.5` — 6-Column 16:9 App Library & Bidirectional Sort |
|---|---|
| ![v1.3.5 Discover](docs/gallery/v1.3.5/07-discover-watch-next.jpg) | ![v1.3.5 App Library](docs/gallery/v1.3.5/09-app-library-6col-sort.jpg) |

| New in `v1.3.5` — Floating Media Mini-Player | New in `v1.3.5` — Matcher Radio Add-on (9th Official Add-on) |
|---|---|
| ![v1.3.5 Media Mini-Player](docs/gallery/v1.3.5/03-media-mini-player-vinyl.jpg) | ![v1.3.5 Matcher Radio](docs/gallery/v1.3.5/04-radio-addon-liquid-clear.jpg) |

👉 **[Explore the full `v1.3.5` Photo Gallery (all 67 screens, Control Center drawer, folders, sharp corners & add-ons) → `docs/GALLERY.md`](docs/GALLERY.md)**

---

## Highlights & Features

### 1. Real-Time Liquid Glass 2.0, 7-Style Glass Material System, Typography Engine & Live Video Glass (`v1.2.0` – `v1.3.5`)
- **Language-Proof 2-Row Responsive Top Bar, Auto-Size Hero Titles & Universal Control Center Wallpaper/Video Skip (`v1.3.5`):** Rebuilt Home's top-bar layout solver (`computeSmartTopBarPlan`) into a 5-stage responsive layout that automatically stacks the date cleanly below the clock across the full header width whenever wide pills need room (eliminating `"MONDA…"` clipping and aligning `PM`/`|`/`date` on one baseline when inline), fits all 7 English wide pills in one sleek compact row, and **automatically wraps into 2 balanced right-aligned rows (`82 dp` tall ≤ `99.5 dp` left clock+date column = zero extra vertical height!)** for longer locales (`cs`, `de`, `fr`, `ru`, `el`, `pt`, etc.) and when the Media Vinyl pill appears — with full 2D D-pad navigation, dead-centered Vinyl (`26 dp`) & top-bar app icons in both 1-row and 2-row modes, and a strict No-Gibberish Invariant (never `"I…"`/`"R…"` stubs or empty wide boxes); added smooth **auto-size scaling for long Hero app & folder titles** above the Dock (`computeHeroTitleSp`, keeping short titles at `68 sp` while fitting long titles like *"Screen Recording App"* cleanly with zero `"…"` and zero vertical bounce); removed the intrusive `aerialQuickRow` strip from Control Center's tile grid and moved a **universal live-skip action** into Control Center's expandable **Settings** drawer supporting **Apple Aerial**, **Local/USB videos** (even advancing cleanly when a single file was picked if 2+ videos exist), **Picsum web photos**, **Local/USB photo galleries**, and multi-file themes without closing Control Center; and fixed `GlassView`'s focus ring freezing mid-glide when clicking top-bar pills with a mouse/air-mouse (`snapGlassToTarget`).
- **Local & USB Video/Photo Wallpapers, Phone QR Media Manager, Universal Screensaver Picker, Bidirectional App Library Sorting, Recents Grid & 2-Row CC Header + VPN Icon (`v1.3.4`):** Added **Local & USB background videos** (`.mp4`/`.mov`/`.mkv`/`.webm`/`.m4v` with 4-state *Home & Screensaver / Home only / Screensaver only / Off* target) and **Local & USB photo wallpapers** (`.jpg