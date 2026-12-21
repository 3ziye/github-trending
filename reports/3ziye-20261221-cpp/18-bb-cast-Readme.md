# BB Cast

[![License: PolyForm Noncommercial 1.0.0](https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-blue.svg)](https://polyformproject.org/licenses/noncommercial/1.0.0)
[![Status: Actively Developed](https://img.shields.io/badge/status-actively--developed-brightgreen.svg)](#maintenance)

**Source-available. Free for noncommercial use; commercial use requires a separate license.** See [License](#license).

English · [简体中文](README.zh-CN.md) · [Website](https://imbbbbb.github.io/bb-cast/) · [Releases](https://github.com/imbbbbb/bb-cast/releases)

BB Cast is an app for Android TVs and TV boxes. It serves a web page on your local network (port `6688`). Open it in a browser on your phone or computer to push and install APKs, type text into the TV, and use your phone as a remote. Pushing, typing and remote control stay on your local network; the only thing that goes online is the check for new versions, which you can turn off (see [Online updates](#online-updates)).

Current version: `1.1.4`. Supports Android 9 and later (`armeabi-v7a`, `arm64-v8a`). Tested mainly on Sony TVs (Android 12). See [CHANGELOG.md](CHANGELOG.md) for release history.

## Features

- **Push and install**: choose APK files on your phone (including `.apk.1` files renamed by WeChat), or drag them onto the web page on your computer, several at once. The TV first asks "Receive xx.apk?"; the upload starts only after you accept, then Android shows its install prompt. Both the web page and the TV keep a history with progress, results and the reason for any failure (older version, signature conflict, not enough storage, cancelled…). Installed apps can be opened with one click.
- **Remote typing**: when you open a text field on the TV, the BB Cast keyboard appears and the web page switches to "Input". What you type on your phone, including Chinese, appears in the TV's text field as you type. You can also type with the TV remote (or by touch on touchscreen devices) on the BB Cast keyboard (pinyin, English, symbols), and switch back to the system keyboard with the globe key.
- **Remote control**: D-pad, OK, Back, Home, Menu, volume, mute, TV settings and standby; hold the D-pad or volume keys to repeat. Switch the remote tab to **Trackpad** for a translucent dot cursor (slide to move, tap to click, two-finger scroll, press-and-hold; supports full-screen touch and press-and-drag under ADB debugging, and accessibility node clicks in other modes for sideloaded phone apps). On a computer you can use both the keyboard and mouse. The remote page shows a periodically refreshed screenshot of what's on the TV (requires Android 11+ and the Accessibility service).
- **Several TVs**: when more than one TV on your network runs BB Cast, you can switch between them on the web page.
- **Device authorization**: scanning the QR code on the TV lets you in right away. A new device that types the address by hand must be allowed on the TV. Allowed devices are remembered and can be removed in the TV settings.
- **Self-check and diagnostics**: the self-check page on the TV lists whether each feature works and why not, and jumps to the setting that fixes it. From the web page you can export a diagnostics file with the TV brand and model, Android version, the state of the input method, accessibility and other settings, the self-check results and logs. Private details are removed on export (TV name, Wi-Fi name and device names become `<名称>`, IP addresses keep only the first two parts, no tokens, keys or password-field content), so you can attach it to a GitHub issue as is.
- **About**: the last item in the TV settings shows the version, repository & website links, and a QR code to contact the author on Telegram (generated on the TV, no network needed). The web page also links to GitHub and Telegram at the bottom.
- **Languages**: English, Simplified Chinese, Traditional Chinese, Japanese and Korean. The TV follows the TV's system language and the web page follows your browser; other languages show English. The TV keyboard only has pinyin and English: pinyin is the default in Simplified Chinese, English in the other languages (the 中 key still works and types Simplified Chinese). For Traditional Chinese, Japanese and Korean, type on your phone: anything your phone's keyboard can type works.

## Install

1. Download the latest APK from the [website](https://imbbbbb.github.io/bb-cast/) (hosted directly on the site) or [GitHub Releases](https://github.com/imbbbbb/bb-cast/releases), copy it to a USB drive, and install it with a file manager on the TV (the first time, Android asks you to allow installing unknown apps).
2. To update later: when a new version is available, the top of the BB Cast home screen shows "New version x.y.z · Update"; press Update (see below). You can also push the new APK from the web page's Upload tab. After updating, the service restarts by itself, the web page reconnects, and your settings and history are kept.

### Online updates

- B