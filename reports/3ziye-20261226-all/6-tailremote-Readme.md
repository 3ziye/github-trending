<div align="center">

<br />

<img src="docs/assets/logo.png" width="88" height="88" alt="TailRemote" />

# TailRemote

**The fastest remote desktop. 0.5 MB native host (macOS · Windows · Linux) over Tailscale & LAN.**

**[Native Apps: iPad, Android, Desktop & Steam Deck (via Steam) · Join TestFlight →](https://tailremote.com/apps)**

**[Website](https://tailremote.com)** &nbsp;·&nbsp; **[Docs](https://tailremote.com/docs)** &nbsp;·&nbsp; **[#1 Benchmark](https://tailremote.com/blog/fastest-remote-desktop-benchmark)** &nbsp;·&nbsp; **[Mac Benchmark](https://tailremote.com/blog/best-remote-desktop-for-mac-benchmark)** &nbsp;·&nbsp; **[Support](https://buymeacoffee.com/lewisorton)**

<sub>
<b>English</b> ·
<a href="docs/i18n/README.zh-CN.md">简体中文</a> ·
<a href="docs/i18n/README.zh-TW.md">繁體中文</a> ·
<a href="docs/i18n/README.ja.md">日本語</a> ·
<a href="docs/i18n/README.ko.md">한국어</a> ·
<a href="docs/i18n/README.de.md">Deutsch</a> ·
<a href="docs/i18n/README.fr.md">Français</a> ·
<a href="docs/i18n/README.es.md">Español</a> ·
<a href="docs/i18n/README.pt.md">Português</a>
</sub>

<br /><br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/hero-light.svg" />
  <img src="docs/assets/hero-dark.svg" width="900" alt="TailRemote: under-0.5 MB native macOS, Windows, and Linux (Wayland) remote desktop host streaming 120fps hardware HEVC via P2P WebRTC to any browser over Tailscale or LAN" />
</picture>

</div>

<br />

> Every modern browser already decodes hardware HEVC over WebRTC. Your devices already share an encrypted WireGuard tunnel. Yet remote desktop software still demands 100 MB Electron clients, cloud accounts, and third-party relays.
>
> **TailRemote is the missing 0.5 MB native host.** Install it on macOS, Windows, or Linux (Wayland), open a link or scan a QR code on any desktop, iPad, or phone, and your screen is right there - at up to 120fps, peer-to-peer.

<br />

## Real-World Benchmark

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/bench-apps-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/bench-apps-light.svg" />
  <img src="docs/assets/bench-apps-dark.svg" width="900" alt="TailRemote 9-App Benchmark (240 ms RTT)" />
</picture>

<sub>**[▶ 4K60 Video](https://www.youtube.com/watch?v=Bq3B-bukrRM)** · **[Full Report](https://tailremote.com/blog/fastest-remote-desktop-benchmark)** · **[Mac Benchmark](https://tailremote.com/blog/best-remote-desktop-for-mac-benchmark)** · **[Benchmark Repo](https://github.com/LewisOrton/remote-desktop-benchmark)**</sub>
</div>

<br />

## Quick Start

Ask your agent to install it:

```text
Read https://tailremote.com/SKILL.md and install TailRemote on this machine
```

Or, if you prefer the traditional way:

| Platform | Download |
| :--- | :--- |
| **macOS** · 14.0+ (Apple Silicon) | [TailRemote-arm64.dmg](https://github.com/LewisOrton/tailremote/releases/latest/download/TailRemote-arm64.dmg) (0.50 MB) · [R2 Mirror](https://dl.tailremote.com/releases/latest/TailRemote-arm64.dmg) |
| **Windows** · 10 / 11 (x64) | [TailRemote-windows-x64-setup.exe](https://github.com/LewisOrton/tailremote/releases/latest/download/TailRemote-windows-x64-setup.exe) (0.53 MB) · [Portable .zip](https://github.com/LewisOrton/tailremote/releases/latest/download/TailRemote-windows-x64.zip) · [R2 Mirror](https://dl.tailremote.com/releases/latest/TailRemote-windows-x64-setup.exe) |
| **Linux** · Wayland ([Support Matrix](linux/README.md)) | [Arch `.pkg.tar.zst` & Ubuntu/Debian `.deb`](https://github.com/LewisOrton/tailremote/releases/latest) (~0.32 MB) |

1. **Install the host** on the machine you want to control - on macOS, drag **TailRemote.app** to `/Applications` and grant **Screen Recording** & **Accessibility**; on Windows, run the single-file installer (see [windows/README.md](windows/README.md)); on Linux (Wayland), install the `.pkg.tar.zst` or `.deb` package and enable `tailremote-host.service` (see [linux/README.md](linux/README.md) for the full support matrix).
2. **Enable HTTPS Certificates** in your [Tailscale Admin Console](https://login.tailscale.com/admin/dns) - or switch TailRemote to **LAN / VPN** mode for local networks, Headscale, NetBird, ZeroTier, or custom WireGuard.
3. **Connect** by opening `https://<your-machine>.ts.net:7443` in any browser or scanning the QR code in TailRemote - no TailRemote viewer app needed (in Tailscale mode, your viewing device needs tailnet access; in LAN / VPN mode, open directly).

> **Restrictive Tailscale grants / firewalls:** the web UI uses `tcp:7443`, while WebRTC media uses ephemeral peer-to-peer UDP (`udp:*`). Allow both from viewer to host so ICE does not stall at `checking`.

<br />

## How It Compares

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/compare-dark.svg" />
  <source media="(pref