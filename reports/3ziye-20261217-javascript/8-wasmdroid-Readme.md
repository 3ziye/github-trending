<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/wasmdroid-header-dark.svg">
    <img src="docs/wasmdroid-header-light.svg" width="549" alt="wasmdroid">
  </picture>
</h1>

wasmdroid is an independent open-source project. It is not affiliated with, endorsed or sponsored by Google LLC, the LineageOS project or microG. Android and Google Play are trademarks of Google LLC. See [Legal](https://wasmdroid.dev/legal).

For the wasmdroid mascot, where it is modelled on the Android robot: The Android robot is reproduced or modified from work created and shared by Google and used according to terms described in the [Creative Commons 3.0 Attribution License](https://creativecommons.org/licenses/by/3.0/).

Android 15, 16 and 17 (LineageOS 22.2, 23.2 and 24) running entirely in a browser tab: https://wasmdroid.dev

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/page-dark.png">
    <img src="docs/screenshots/page-light.png" width="74%" alt="wasmdroid.dev on a computer: Android's home screen on the stage, with the controls and the settings beside it">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/phone.png">
    <img src="docs/screenshots/phone-light.png" width="21%" alt="The page on a phone-sized window: the phone on top, its controls in two rows under it">
  </picture>
</p>
<p align="center"><sub>On a computer and on a phone-sized window, dark or light as your GitHub theme</sub></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/apps.png">
    <img src="docs/screenshots/apps-light.png" width="49%" alt="Android's app drawer in the phone: the apps that come with it">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/aurora.png">
    <img src="docs/screenshots/aurora-light.png" width="49%" alt="Aurora Store in the phone, on its home screen after an anonymous login">
  </picture>
</p>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/fennec.png">
    <img src="docs/screenshots/fennec-light.png" width="49%" alt="Fennec in the phone showing Wikipedia's Android article, with Private relay chosen under Internet">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/files.png">
    <img src="docs/screenshots/files-light.png" width="49%" alt="Add files: the portal beside the phone sends a 300 MB file into the phone's Download folder">
  </picture>
</p>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/terminal.png">
    <img src="docs/screenshots/terminal-light.png" width="49%" alt="The root terminal beside the phone: uname -a, Android 17, arm64-v8a and 4 CPUs">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/relay-guide.png">
    <img src="docs/screenshots/relay-guide-light.png" width="49%" alt="The private relay guide: open a terminal, run one command, then Use my relay">
  </picture>
</p>
<p align="center"><sub>The app drawer · Aurora Store · A website in Fennec through a private relay · Add files · the root terminal · the private relay guide</sub></p>

Built on [unkernel](https://github.com/pithings/unkernel) by Pooya Parsa (@pi0): the Linux kernel compiled to
WebAssembly. The Android port lives in the fork in `./unkernel` (branch `wasmdroid/v3`).

## What you can do

- Choose Android 15, 16 or 17, then start it in a tab: the phone is ready to touch about 2.6 s after Start.
- Each version keeps its own saved phone and its own data. Save and switch saves your phone, then opens another
  version; it gets that version's files while it saves. A shared phone or a phone file opens on its own version.
- Use the phone on a stage with its controls beside it. The settings have two groups: Phone (CPUs 4 or 8, Screen
  1080p or 1440p, Theme Auto, Dark or Light) and Internet (wasmdroid's relay or a private relay). Android 15 and 16
  start from one saved phone, 1440p with 4 CPUs; Android 17 has saved phones for both screens and both CPU counts.
- Browse the internet in the phone.
- Sign in with a Google account (Google Play services through microG) and install apps with Aurora Store.
- Install your own apps: drop or pick a `.apk`, or an app bundle (`.apks`, `.xapk`, `.apkm`). Games in `.xapk` files
  get their game data.
- Move files in and out of the phone. Add files puts files from your computer in the phone's Download folder. Get files
  saves the phone's files to your computer: one file, or a folder's files as one `.zip`. On a wide window a portal
  beside the phone takes dropped files.
- Open a root terminal into the phone: Terminal, beside the phone. On a phone or a narrow window it is a line console.
- Save my phone in this browser and continue it later, or download the