<p align="center"><img src="assets/branding/wsm-icon.png" width="128" alt="WSM icon"></p>
<h1 align="center">WSM</h1>
<p align="center"><strong>Windows Subsystem for macOS</strong><br>Like WSL — but for macOS apps.</p>
<p align="center"><img src="assets/branding/release-badge.svg" alt="Release 0.2.6"> <img src="assets/branding/platform-badge.svg" alt="Windows x64 and Windows on ARM64"> <img src="assets/branding/runtime-badge.svg" alt="macOS Tahoe"></p>

WSM brings macOS applications to your Windows desktop. Inspired by the convenience of WSL, it manages a virtualized macOS runtime in the background and presents supported apps in their own windows alongside your Windows applications.

After setup, add an app through the WSM library or open a supported Mac installer from File Explorer. WSM integrates app windows with the Windows taskbar, offers Start menu and desktop shortcuts, and provides shared clipboard and Windows drive access. The runtime can pause when idle and resume when needed.

> **Still in development — for users and media:** WSM is not yet fully stable or a finished product. Version 0.2.6 improves responsiveness with approximately 60 fps app streaming and roughly 30 ms input-to-picture response in development measurements. It adds AMD and Windows-on-ARM support paths and regular iOS Simulator support. Hardware and application compatibility still vary; physical AMD/ARM64 validation remains limited, and software emulation on ARM64 is substantially slower.

Please search existing [issues](https://github.com/mxhm11cr/WSM/issues) before opening a new one. Add useful details and diagnostics to an existing report when it matches your problem, rather than posting duplicates or repeated requests for updates. This project is still at the beginning: we need time to investigate, test and improve it. Thank you for giving us room to work and helping with clear, respectful reports.

[Download 0.2.6](https://github.com/mxhm11cr/WSM/releases/download/v0.2.6/WSM-Setup-0.2.6.exe) · [Getting started](#getting-started) · [Discord](https://discord.gg/xYSAg4SfAJ) · [Features](#features) · [Screenshots](#screenshots) · [Performance](#performance) · [How it works](#how-it-works) · [FAQ](#faq)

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

## Features

- **Individual app windows** — macOS applications appear alongside Windows applications, with their own taskbar icons.
- **Native-style sizing and menus** — resize app windows from their edges; app scaling follows Windows display scaling, and the app's real File, Edit and View menus appear on hover.
- **Fullscreen apps** — use the green window button, F11 or Alt+Enter; press Esc to return to the previous window size.
- **App library and installation** — manage apps from WSM or open supported `.dmg`, `.pkg`, and `.app` files.
- **System Apps folder** — 38 built-in macOS apps, including Finder, System Settings, Terminal, Activity Monitor, Console, Disk Utility, Calculator, Notes and Preview.
- **Xcode workflows** — automated first-launch component setup and license handling, including after Xcode updates.
- **iOS Simulator** — run simulator devices alongside Windows applications, with a lighter device profile and regular support in 0.2.6.
- **Responsive streaming and input** — approximately 60 fps app windows, lower key/click latency and preserved macOS animations in new installations.
- **GPU acceleration on supported hosts** — a virtual GPU exposes Metal support; graphics-driver and hardware compatibility still apply.
- **One installer for x64 and ARM64 PCs** — hardware virtualization on supported Intel/AMD systems, and a slower software-emulated runtime on Windows on ARM64.
- **Desktop integration** — shortcuts, clipboard sharing, AltGr input, file dra