<p align="center">
  <img src="docs/gallery/v1.2.2/00-matcher-banner.jpg" alt="Matcher — Liquid Glass Android TV Launcher" width="760" />
</p>

# Matcher — Liquid Glass Android TV / Google TV Experience

**Matcher** is an ad-free, Apple tvOS 26–inspired Liquid Glass launcher, modular add-on suite, and automated deployment kit for **Android TV / Google TV** (Android 13/14+, built on top of [CleanYourTV](https://github.com/Gathin23/cleanyourtv)).

Designed to run smoothly even on 2 GB RAM streaming boxes (reference device: **Xiaomi TV Box S 3rd Gen**, `MiTV-AFMU0`, Android 14 / SDK 34), Matcher turns Google TV into a fast, clutter-free living-room interface with optical Liquid Glass refraction, system-wide overlays, smart-home controls, and zero sponsored home-screen ads.

> **Documentation hub:**
> - **Incremental Updates (Users & AI Agents — Skip Debloat!):** [`UPDATE.md`](UPDATE.md) & [`CHANGELOG.md`](CHANGELOG.md)
> - **Amazon Fire TV (experimental, redirect-only):** [`docs/amazon-fire-tv.md`](docs/amazon-fire-tv.md)
> - **Visual Gallery (`v1.2.5` — Sharp Corners & Liquid Clear + `v1.2.2` + `v1.1.2` + 43 `v1.1.1` full-UI shots):** [`docs/GALLERY.md`](docs/GALLERY.md)
> - **Users (Czech guide):** [`docs/README-cs.md`](docs/README-cs.md)
> - **Contributors & Translators:** [`CONTRIBUTING.md`](CONTRIBUTING.md)
> - **AI Coding Agents:** [`AGENTS.md`](AGENTS.md) and [`SKILL.md`](SKILL.md)

---

## Visual Showcase (`v1.2.5` — *Sharp Corners*, Glare-Free *Liquid Clear* & Live Refraction)

[![Gallery Release](https://img.shields.io/badge/Gallery-v1.2.5_(58_Screenshots)-38BDF8?style=flat-square)](docs/GALLERY.md)

| New in `v1.2.5` — Sharp Corners *Liquid Clear* Home & Dock | New in `v1.2.5` — Sharp Corners Recents App Switcher |
|---|---|
| ![v1.2.5 Home Screen](docs/gallery/v1.2.5/01-home-sharp-liquid-clear.jpg) | ![v1.2.5 Recents Switcher](docs/gallery/v1.2.5/02-recents-sharp-liquid-clear.jpg) |

| New in `v1.2.5` — Sharp Corners App Library | New in `v1.2.5` — Floating Layer-3 Tile Context Menu |
|---|---|
| ![v1.2.5 App Library](docs/gallery/v1.2.5/03-app-library-sharp-liquid-clear.jpg) | ![v1.2.5 Context Menu](docs/gallery/v1.2.5/04-context-menu-sharp-liquid-clear.jpg) |

| *Liquid Clear* Control Center & Media Player | 7-Style Glass Picker (Nested Crystal Over Settings) |
|---|---|
| ![Liquid Clear Control Center](docs/gallery/v1.2.2/03-control-center-liquid-clear.jpg) | ![7-Style Glass Picker](docs/gallery/v1.2.2/07-glass-style-picker.jpg) |

👉 **[Explore the full `v1.2.5` Photo Gallery (all 58 screens, submenus, quick bars & add-ons) → `docs/GALLERY.md`](docs/GALLERY.md)**

---

## Highlights & Features

### 1. Real-Time Liquid Glass 2.0, 7-Style Glass Material System, Sharp Corners & Live Video Glass (`v1.2.0` – `v1.2.9`)
- **CleanYourTV `v3.7.0` Sync, 36 Languages, Vivid Netflix/YouTube Glow, USB `wait_storage` & Safety Guards (`v1.2.9`):** Expanded localization to **36 languages** across Matcher Launcher and all 9 add-ons (adding Japanese `ja`, Greek `el`, and Slovenian `sl` — `315/315` add-on locale sets validated); upgraded `AppAdapter.vividColor` to `32×32` so Netflix/YouTube banners radiate vivid red instead of grey; integrated upstream `sleep-timer` late-alarm recovery (`Timer.due` / `Timer.retryOnce`), adopted USB storage `wait_storage` auto-refresh, Fire TV Appstore tile (`com.amazon.venezia`), Google TV 14 `pano.action.SLEEP` screensaver fallback, and Skyworth/Coocaa multi-user + Amlogic stock-launcher safety guards in `LocalAdbClient`.
- **Scrollable Overflow Dock, Interactive Auto-Screensaver, Full Mouse Support, 6 Window Animations & Android 14 Reliability (`v1.2.8`):** Pin up to **16** apps in the Dock (horizontal carousel with auto-hiding directional chevron + ambient-reactive bottom liquid scrollbar, one-time exceed explanation, and live overflow support in *Replace*, *Edit dock*, and *Move*); full interactive parity between automatic Android TV `ClockDream` and manual Screensaver (music skip/play-pause, Aerial skip/pin, volume pass-through); comprehensive single-click, right-click, wheel, and drag-slider **Mouse / Air-Mouse** support across Launcher, Screensaver, and all 9 add-ons; **6 GPU 60 FPS window animation styles** (*Liquid Rise*, *Depth Zoom*, *Side Slide*, *Elastic Pop*, *Soft Fade*, *Instant Fade*) localized in all 33 languages; autonomous Android 14 post-update `HomeKeyService` self-healing (eliminating 500 ms key-filter lag/repeat bursts); seamless Liquid Glass backdrop handoff & caching when opening Radio/add-ons from the Media Mini-Player arrow or external intents; and unclipped focused Radio station rows.
- **9th Official Add-on (BYOS Internet Radio), 60 FPS `GlassKit`, Spatial Pill Glow & Phone QR App Rename Fix (`v1.2.7`):** Added **Matcher Radio** (`com.ryslavy.matcher.radio` — zero preloaded stations, Phone QR CSV/M3U/PLS/ASX web editor, optional Radio Browser search, background `MediaSession` + live ICY track metadata, crisp vector media controls, 33 locales); ported 