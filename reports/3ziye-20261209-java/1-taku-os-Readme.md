<h1 align="center">Taku OS</h1>

<p align="center"><img src="docs/media/taku-os-banner.webp" alt="Taku OS — Every era needs its OS, for your phone" width="100%"></p>

<p align="center"><strong>An open-source operating system for your phone, built for the AI era.</strong></p>

<p align="center">AI runs as part of the operating system. The on-device agent works across supported apps, generates new apps on demand, accesses your camera and sensors, and coordinates background workspaces within explicit permission boundaries.</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-blue.svg" alt="License: Apache-2.0"></a>
  <a href="https://github.com/Taku-OS/taku-os/releases/latest"><img src="https://img.shields.io/github/v/release/Taku-OS/taku-os?label=Latest%20Release" alt="Latest Release"></a>
  <a href="https://github.com/Taku-OS/taku-os/actions/workflows/ci.yml"><img src="https://github.com/Taku-OS/taku-os/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://discord.gg/NYK47Ngucm"><img src="https://img.shields.io/badge/Discord-Join%20Community-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://trendshift.io/repositories/374755"><img src="https://img.shields.io/badge/Trendshift-Trending-orange" alt="Trendshift"></a>
</p>

<p align="center"><a href="#get-started">Get started</a> · <a href="#community-showcase">Showcase</a> · <a href="https://docs.taku.ai/os/">Docs</a> · <a href="https://github.com/Taku-OS/taku-os/releases">Releases</a> · <a href="https://taku.ai">Website</a> · <a href="https://discord.gg/NYK47Ngucm">Discord</a> · <a href="LICENSE">License</a></p>

<p align="center">English | <a href="README.zh-CN.md">简体中文</a> | <a href="README.ja.md">日本語</a></p>

---

## What is Taku OS?

Taku OS is built on Android 17 and runs regular Android apps. Connect your own model API key (BYOK) or sign in with a ChatGPT subscription to power the on-device agent.

Most phone assistants stay inside one app and wait for a question. In Taku OS, the agent lives inside the system and uses standard Android interfaces, background displays, and hardware services directly. Tasks can span apps, camera input, and system settings, and every setting exposed to the GUI is also reachable by the agent through the same source of truth.

This repository open-sources the Taku OS system components, agent UI, SDK, plugin host, ROM integration tooling, and engineering documentation under Apache-2.0. The full upstream AOSP/LineageOS source tree, hosted server-side services, Taku for Mac, and the hosted Marketplace are maintained separately and are not part of this repository.

| Way to try | Supported target | Where to start |
| --- | --- | --- |
| **Physical phone** | Pixel 9 (`tokay`), Android 17 | [Mobile quickstart](https://docs.taku.ai/quickstart/mobile/) · [Latest release](https://github.com/Taku-OS/taku-os/releases/latest) |
| **ARM64 emulator** | Apple Silicon (M1+) or ARM64 Linux (KVM) | [ARM64 image](https://github.com/Taku-OS/taku-os/releases/latest/download/TakuOS-emulator-arm64-images.tar.gz) · [Emulator guide](https://docs.taku.ai/os/install/emulator/) |
| **Windows x86_64 emulator** | Windows x86_64 preview (subset of ARM64 modules) | [x86_64 preview release](https://github.com/Taku-OS/taku-os/releases/tag/emulator-x86_64-202612030738) |
| **Local SDK (30 seconds)** | macOS / Linux / Windows with Node.js 22+ | [`docs/first-change.md`](docs/first-change.md) |

---

## Get started

> [!WARNING]
> **Research Preview:** Taku OS is in early development for testing and engineering work. Preview ROMs are `userdebug` builds signed with public AOSP development keys (`test-keys`) for unlocked bootloaders. **Never re-lock the bootloader (`fastboot flashing lock`) after flashing**, do not sideload untrusted APKs, and do not install Taku OS on a primary work or banking phone.

### Choose how to try Taku OS

**On a Pixel 9 (`tokay`)**

You need a computer, a Pixel 9 (`tokay`) with an unlocked bootloader, and a data-capable USB cable. Other Android models are not verified yet. Back up your phone and check [device status](https://docs.taku.ai/os/capabilities/status/) (or [docs/current-status.md](docs/current-status.md)) before flashing.

[Mobile quickstart guide](https://docs.taku.ai/quickstart/mobile/) · [Latest Pixel 9 release](https://github.com/Taku-OS/taku-os/releases/latest) · [Recovery helper](https://github.com/Taku-OS/taku-os/releases/latest/download/TakuOS-tokay-recovery.zip) · [Release manifest (`latest.json`)](https://github.com/Taku-OS/taku-os/releases/latest/download/latest.json)

**In an emulator**

- **Apple Silicon Mac (M1+) or ARM64 Linux with KVM:** [Download the ARM64 emulator image](https://github.com/Taku-OS/taku-os/releases/latest/download/TakuOS-emulator-arm64-images.tar.gz) ([SHA-256](https://github.com/Taku-OS/taku-os/releases/latest/download/TakuOS-emulator-arm64-images.tar.gz.sha256)) and follow the [Emulator guide](https://docs.