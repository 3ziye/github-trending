<p align="center"><img src="assets/branding/wsm-icon.png" width="128" alt="WSM icon"></p>
<h1 align="center">WSM</h1>
<p align="center"><strong>Windows Subsystem for macOS</strong><br>Like WSL — but for macOS apps.</p>
<p align="center"><img src="assets/branding/release-badge.svg" alt="Release 0.2.9"> <img src="assets/branding/platform-badge.svg" alt="Windows x64 and Windows on ARM64"> <img src="assets/branding/runtime-badge.svg" alt="macOS Tahoe"></p>

WSM brings Mac applications directly to your Windows desktop. Inspired by the app-focused workflow of WSL, it handles macOS setup, startup and background services for you. Open supported Mac apps from WSM, the Start menu or their shortcuts, and use them in individual windows alongside your Windows applications.

After setup, add an app through the WSM library or open a supported Mac installer from File Explorer. WSM integrates app windows with the Windows taskbar, offers Start menu and desktop shortcuts, and provides shared clipboard and Windows drive access. The runtime can pause when idle and resume when needed.

> **Ready for everyday use:** WSM with macOS Tahoe (26) is generally stable for daily use, including supported Mac apps, Xcode and iOS Simulator. App and hardware compatibility can still vary. **macOS 27 remains experimental** and is still being refined; some workflows, menus and scrolling can be slower.

Please search existing [issues](https://github.com/mxhm11cr/WSM/issues) before opening a report. If one matches your problem, add your details there. Include the WSM diagnostic report and, for setup problems, the matching logs and screen capture so we can reproduce and investigate it.

[Download 0.2.9](https://github.com/mxhm11cr/WSM/releases/download/v0.2.9/WSM-Setup-0.2.9.exe) · [Getting started](#getting-started) · [Discord](https://discord.gg/xYSAg4SfAJ) · [Features](#features) · [Screenshots](#screenshots) · [Performance](#performance) · [How it works](#how-it-works) · [FAQ](#faq)

> **Official downloads only:** get WSM from [this repository's Releases page](https://github.com/mxhm11cr/WSM/releases). Do not download WSM installers or repackaged builds from other websites or mirrors.

## See it running

### iOS Simulator on Windows

https://github.com/user-attachments/assets/9007e6b3-848b-4b0f-9528-843d5ef581c4

[Watch the full iOS Simulator video](docs/media/ios.mp4)

iOS Simulator is now a supported feature, rather than experimental. For the best experience, use a PC with **at least 16 GB RAM**, and allocate **at least 8 GB RAM and preferably 6 or more vCPUs** to the macOS runtime in WSM Settings.

### Xcode on Windows

https://github.com/user-attachments/assets/7b23a0ef-dd69-4a2f-863e-96a033fb521e

[Watch the full Xcode video](docs/media/xcode.mp4)

### GarageBand on Windows

https://github.com/user-attachments/assets/bd40b507-60a3-48b9-a1b2-0593067ff6a4

[Watch the full GarageBand video](docs/media/garage.mp4)

### Logic Pro — community screenshot

![Logic Pro running in WSM — screenshot contributed by a user](docs/media/logicpro.webp)

Logic Pro screenshot contributed by a WSM user. Individual app results and workflows may vary.

### Safari on Windows

https://github.com/user-attachments/assets/e5e10dcc-f928-4ec8-910c-68377bc18349

[Watch the full Safari video](assets/videos/safari.mp4)

### WSM App Library

https://github.com/user-attachments/assets/dc418428-faef-4d71-acfd-998a7267f0c0

[Watch the full library video](assets/videos/library.mp4)



## New in 0.2.9

- **Mac mode:** open the complete macOS desktop in one window from **Settings > Mac mode**, or keep using separate Mac app windows.
- **More reliable setup:** handle Recovery's language picker, retry an installation that returns to Recovery, and explain blocked programs or broken runtime entries.
- **Better desktop integration:** improved title-bar dragging, resizing, rounded corners, menus and non-US keyboard input.
- **Clearer diagnostics:** one main **logs/wsm.log** with system details, setup stages and errors, plus diagnostic export from **Settings > Help**.
- **13 interface languages**, including Turkish, and switching between macOS 27 and Tahoe from Settings.

See the [0.2.9 release notes](docs/RELEASE-0.2.9.md) for the changes, update instructions and known issues.

## Features

- **Individual app windows** — macOS applications appear alongside Windows applications, with their own taskbar icons.
- **Mac mode** — optional (Settings > Mac mode): the whole macOS desktop, with its menu bar, Dock and every app, in one resizable window; F11 makes it fullscreen, and **Open** next to it in Settings brings it back after you close it.
- **Native-style sizing and menus** — resize app windows from their edges; app scaling follows Windows display scaling, and the app's real File, Edit and View menus appear on hover.
- **Fullscreen apps** — use the green window button, F11 or Alt+Enter; press Esc to return to the previous window size.
- **App library and installation** — manage apps f