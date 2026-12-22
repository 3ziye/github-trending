<div align="center">

<p>
  <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-TW.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.es.md">Español</a> · <a href="./README.fr.md">Français</a>
</p>

<p>
  <img src="./docs/assets/readme/en/hero.svg" width="100%" alt="Dive Makeup — Source-available cross-platform Skydive alternative, real-time visual desktop tutor and controllable AI Computer Use companion in 100% Go and MyGo Native GPU" />
</p>

<p>
  <strong>Source-available, cross-platform Skydive alternative</strong> — a 100% Go + MyGo Native GPU real-time visual desktop tutor &amp; controllable AI Computer Use companion for macOS 14+, Windows 10/11, and Linux (Wayland &amp; X11).
</p>

<p>
  <a href="https://dive.makeup"><img src="https://img.shields.io/badge/Website-dive.makeup-2563EB?style=flat&labelColor=E8F3FF" alt="Website dive.makeup" /></a>
  <a href="https://github.com/web-casa/divemakeup/releases"><img src="https://img.shields.io/github/v/release/web-casa/divemakeup?style=flat&label=Release&labelColor=E8F3FF&color=2563EB" alt="Latest Release" /></a>
  <a href="https://github.com/web-casa/divemakeup/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/web-casa/divemakeup/ci.yml?branch=main&style=flat&label=CI&labelColor=E8F3FF&color=059669" alt="CI Status" /></a>
  <a href="./go.mod"><img src="https://img.shields.io/badge/Go-1.27.5%20%C2%B7%20CGO%3D0-0284C7?style=flat&labelColor=E8F3FF" alt="Go 1.27.5 CGO=0" /></a>
  <a href="./docs/adr/0002-m1-readonly-boundaries.md"><img src="https://img.shields.io/badge/Default%20Mode-M1%20Read--Only-059669?style=flat&labelColor=ECFDF5" alt="M1 Read-Only Default" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MITNC--1.0-red.svg" alt="License: MITNC-1.0" /></a>
</p>

<p>
  <a href="#looking-for-a-source-available-skydive-alternative">Skydive Alternative</a> ·
  <a href="#product-screenshots">Screenshots</a> ·
  <a href="#whats-new-in-v0712">What's New in v0.7.12</a> ·
  <a href="https://dive.makeup/skills">Skills Catalog</a> ·
  <a href="#downloads--platform-support">Downloads</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#architecture--isolation">Architecture</a> ·
  <a href="#qa-fuzzing--real-os-e2e">QA &amp; Verification</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#design-records--compliance">Compliance</a>
</p>

</div>

---

> [!WARNING]
> **Official Website & Anti-Phishing Notice**
>
> **[https://dive.makeup](https://dive.makeup)** is the **ONLY** official website of Dive Makeup, and **[https://github.com/web-casa/divemakeup](https://github.com/web-casa/divemakeup)** is the **ONLY** official source repository and release channel.
>
> Look-alike domains such as `divemakeup.cn`, `divemakeup.com`, or any other similarly named domains are **NOT** affiliated with this project and may host malware, tampered installers, or scams. Please download binaries **only** from [GitHub Releases](https://github.com/web-casa/divemakeup/releases) or [https://dive.makeup](https://dive.makeup), and verify `SHA256SUMS.txt`.

## Looking for a Source-Available Skydive Alternative?

If you like the live screen-annotation and voice-guided desktop workflow pioneered by **OpenAI Skydive**, but need **Windows 10/11 &amp; Linux support**, **macOS 14+ compatibility**, **source-available auditability**, or **bring-your-own models (BYOK) &amp; local `$0` tutoring**, **Dive Makeup** is built cleanly from scratch for that exact role:

| Dimension | OpenAI Skydive (Proprietary) | Dive Makeup v0.7.12 (Source-Available Alternative) |
| :--- | :--- | :--- |
| **OS Support** | macOS 26+ only at launch | **macOS 14+ (`arm64`/`amd64`)**, **Windows 10/11 (`amd64`/`arm64`)**, **Linux Wayland &amp; X11 (`amd64`/`arm64`)** |
| **License &amp; Runtime** | Closed-source companion inside ChatGPT | **100% Clean-Room MITNC-1.0** (`LicenseRef-MITNC-1.0`, source-available) pure Go + MyGo `v1.0.0-beta.14` Native GPU (~30 MB RSS, zero Electron / WebView) |
| **Models &amp; Pricing** | Locked to ChatGPT Pro / Business Premium | **4-Tier BYOK Model Studio + 5-Backend Local Engine** — Realtime (Qwen Omni, Gemini Live, OpenAI `gpt-realtime-2.1`, Doubao, Custom), L1 Decision, L2 Grounding (`ParentTitle > Name` AX/UIA + SoM + VLM), L3 Planner, plus Built-in / Ollama / LM Studio / Lemonade / oMLX |
| **Desktop Skills** | Proprietary workflows | **13 Official Signed Visual Skills** ([`dive.makeup/skills`](https://dive.makeup/skills)) — MITNC-1.0 (formerly Apache-2.0 in `v0.6.0`–`v0.7.6`), read-only (`guide_only` / `L0`), zero-script packs with offline Ed25519 signing, `agentskills.io` `SKILL.md` compatibility &amp; **Record a Skill** |
| **Default Permissions** | High-privilege desktop automation | **M1 Read-Only by Default** (zero OS write packages linked; explicit opt-in for M1.5 writes; third-party cloud AI 