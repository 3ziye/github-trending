<div align="center">
  <img src="cmd/linker-app/build/icon-256.png" width="112" alt="Linker app icon" />
  <h1>Linker</h1>
  <p><strong>Your network, with clear control.</strong></p>
  <p>A proxy client for people and agents. Desktop app · CLI · Local API · MCP</p>
  <p><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a></p>
  <p>
    <a href="https://github.com/chenhg5/linker/releases/latest"><img src="https://img.shields.io/github/v/release/chenhg5/linker?style=flat-square&color=7891ad" alt="Latest release" /></a>
    <a href="https://github.com/chenhg5/linker/actions/workflows/ci.yml"><img src="https://github.com/chenhg5/linker/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--or--later-7891ad?style=flat-square" alt="License: GPL-3.0-or-later" /></a>
    <a href="https://linux.do"><img src="https://img.shields.io/badge/LINUX-DO-ffb003?style=flat-square&labelColor=3f3f46" alt="LINUX DO" /></a>
  </p>
  <p><a href="https://github.com/chenhg5/linker/releases/latest">Download</a> · <a href="#quick-start">Quick start</a> · <a href="docs/agent-setup.md">Connect your agent</a> · <a href="#documentation">Documentation</a></p>
</div>

---

<p align="center">
  <img src="docs/assets/linker-hero-en.webp" width="1000" alt="Linker on the desktop and on iPhone: the desktop home with live traffic, the selected route, network health and app connections, beside the iPhone home and data usage screens." />
  <br />
  <sub>Linker home · demo data</sub>
</p>

Linker brings desktop controls and agent automation to the same proxy engine. See where traffic goes, choose routes for apps and sites, and inspect the result through a readable YAML profile, a JSON CLI or a local API. It is built on the [sing-box](https://sing-box.sagernet.org/) core, in the spirit of Surge.

**Desktop:** macOS, Windows and Linux, in English, Simplified Chinese or Traditional Chinese (following the system, or chosen in Settings). **Command line:** macOS, Windows and Linux. The features below describe `main`; check the [release notes](CHANGELOG.md) for what ships in each version.

## Why Linker

| | What you can do |
| --- | --- |
| **See your network** | View live traffic and app connections, check network health, explain which rule and node a request uses, and read the core's and Linker's log (secrets masked) on the Logs page. |
| **Choose how traffic travels** | Route apps and sites through a specific node, a country, the fastest line, DIRECT or REJECT. Use Rule, Global or Direct mode. For direct by default with only chosen apps on a line, use Rule mode with **Everything else** (Sites) set to Direct; in Direct mode the Apps page offers it in one click. |
| **Use measured results** | Identify a node's actual exit country and city; choose automatic routes by real download speed rather than latency alone. |
| **Extra proxy ports** | Open more local ports ([listeners](docs/profile.md#listeners-and-sub-rules)), each with its own sub-rule table or line, for example one port per project or device. |
| **Gateway for LAN devices** | Phones, TVs and game consoles that set this computer as their gateway and DNS go through Linker, all their TCP and UDP ([gateway mode](docs/lan-devices.md#gateway-mode); enhanced mode, trusted networks only). |
| **Bring your own configuration** | Import share links, subscriptions and Clash/mihomo configurations. Manage rule subscriptions and readable YAML profiles. |
| **Let an agent help** | Use the same engine through the CLI, local HTTP API, MCP server and installable skill, with structured output and dry-run support. Or ask the [built-in AI assistant](docs/assistant.md) with your own API key: it explains routes and suggests changes you apply. |
| **Separate browser profiles** | An optional Dia/Chromium extension pins an independent profile to a node and checks a website before opening it. |

**Protocols:** VLESS (REALITY / Vision), VMess, Shadowsocks (including 2022 and supported plugins), Trojan, Hysteria2, TUIC, SOCKS5 and HTTP(S). Transports include WebSocket, gRPC, HTTP/2 and HTTPUpgrade, with uTLS fingerprints. See the [profile reference](docs/profile.md) for configuration details and limitations.

## Download

Get packages and `SHA256SUMS` from **[the latest release](https://github.com/chenhg5/linker/releases/latest)**.

| Platform | Package | Getting started |
| --- | --- | --- |
| **macOS · Apple silicon & Intel** | `Linker_<version>_macos.dmg` | Open the disk image and drag Linker to Applications. Universal and per-chip ZIPs are also available. |
| **Windows · x64** | `Linker_<version>_windows_amd64.exe` | Open it: this is the desktop app. (The `.zip` files hold only the command-line tool.) It needs Microsoft WebView2, which Windows 11 and most Windows 10 machines have; Linker offers the download when it is missing. |
| **Windows · ARM64** | `Linker_<version>_windows_arm64.exe` | Use this bu