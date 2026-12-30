<div align="center">

<img src="icon/CapDroid.png" width="128" alt="CapDroid icon">

# CapDroid

**Run Android apps on your Mac in a phone window, without an emulator.**

[![Release](https://img.shields.io/github/v/release/itsivag/capdroid)](https://github.com/itsivag/capdroid/releases/latest)
[![Licence](https://img.shields.io/github/license/itsivag/capdroid)](LICENSE)
![Platform](https://img.shields.io/badge/platform-macOS%2014%2B%20(Apple%20silicon)-lightgrey)

[Website](https://capdroid.xyz/) · [Download](https://github.com/itsivag/capdroid/releases/latest) · [User guide](docs/guide.md) · [Changelog](CHANGELOG.md) · [Report a bug](https://github.com/itsivag/capdroid/issues)

<img src="videos/2-four-phones.jpg" width="800" alt="Four CapDroid phones running side by side on a Mac">

</div>

CapDroid is a small Android phone for macOS. It is built on the `apksim` command in Google's
[Android CLI](https://developer.android.com/tools/agents/android-cli), a hidden, experimental feature that runs a single Android app as
a Mac process. CapDroid adds the rest of the phone: a home screen, recent apps, notifications, sharing between apps, and an adb connection.

**Two programs are called apksim.** The open source project [aglose/apksim](https://github.com/aglose/apksim) is a separate program with
the same name, and CapDroid does not use it. Everywhere else on this page and in the guide, "apksim" means
Google's command.

**How is it different from an AVD?** An Android Virtual Device boots a complete Android system in a virtual machine. CapDroid has no
virtual machine and no system image: each app is an ordinary Mac process.

| | AVD (Android Emulator) | CapDroid |
|---|---|---|
| **Runs** | A full Android system in a virtual machine | Each app as its own macOS process |
| **Setup** | A system image for each Android version | No system image; apksim comes through the Android CLI |
| **Memory** | A set amount of RAM for the whole virtual device | About 300 to 420 MB on the home screen, plus what each open app uses |
| **Android version** | The one you choose | Only the one that apksim comes with |
| **Google Play services** | Google's own, in images that include them | [microG](https://microg.org), a free replacement |
| **`screencap`, `uiautomator dump`** | Yes | Yes, for the app on screen |
| **Debugger** | Yes | Java and Kotlin, for [debuggable apps](docs/guide.md#debuggers) |
| **Android Studio's Layout Inspector** | Yes | Yes, for [debuggable apps](docs/guide.md#android-studios-layout-inspector) |
| **Best for** | Final testing, debugging, older Android versions | Trying apps quickly, and how they work together |

**What does it add to Google's apksim?** Google's `apksim` command shows one app in a window of its own. CapDroid adds:

- a home screen, recent apps, gestures, notifications, widgets and a Settings app
- several apps in one phone, which can share, open each other's screens, and use each other's services and broadcasts
- an app lifecycle as on Android: apps go to the background, are ended and restored, and wake for alarms and jobs
- permission questions, a file picker, and photos and files that all apps share
- microG, a browser, a camera and a gallery
- H.264 and H.265 video, picture-in-picture and splash screens
- Android Studio's debugger and Layout Inspector, and a layout inspector in your browser
- several phones at once, and tablet and desktop sizes

See the [full comparison with Google's apksim](docs/guide.md#compared-with-apksim).

> [!WARNING]
> CapDroid is unofficial and experimental. It depends on an undocumented part of the Android CLI, and any update of the CLI can break it.

## Features

- **Home screen** with gestures, recent apps, notifications, quick settings, shortcuts and widgets
- **Apps work together**: share sheet, deep links, services, content providers and broadcasts
- **adb**: install apps, start activities and send broadcasts from the terminal or Android Studio
- **Several phones at once**, each with its own apps and data
- **Phone, tablet and desktop sizes**, with support for Android emulator skins
- **Google Play services replacement** through [microG](https://microg.org)
- **Mac integration**: drag and drop to install, camera, clipboard, screenshots and screen recording
- **Android Studio's debugger**: attach it to a [debuggable app](docs/guide.md#debuggers), stop at breakpoints and read the values
- **Android Studio's Layout Inspector**: [views and Compose](docs/guide.md#android-studios-layout-inspector) on the phone's live screen in
  Running Devices, with recomposition counts
- **Layout inspector without Studio**: `capdroid inspect` shows the app's views and their properties in your browser, or saves them as
  one HTML file
- **Scripts and AI agents** can see the screen over adb, with `uiautomator dump` and `screencap`
- **Built-in updates**: one click in the menu bar
- **Automated checks**: start many APKs on several device types and get screenshots and a report

## Demo