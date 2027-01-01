---
name: deskdive
description: Native Rust open-source alternative to OpenAI Skydive for Linux, macOS, and Windows. One stripped binary under 25 MiB with <6 ms capture, stdio MCP for coding agents, physical-input pause, and local Confirm gates.
---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/deskdive-logo-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/deskdive-logo-light.png">
  <img alt="DeskDive" src="assets/deskdive-logo-light.png" width="260">
</picture>

<p><strong>Native Rust open-source alternative to OpenAI Skydive. Give any AI model or coding agent desktop eyes and hands in one binary under 25 MiB.</strong></p>

<p><strong>English</strong> | <a href="README.zh-CN.md">简体中文</a> | <a href="docs/i18n/README.de.md">Deutsch</a> | <a href="docs/i18n/README.ja.md">日本語</a> | <a href="docs/i18n/README.ko.md">한국어</a> | <a href="docs/i18n/README.es.md">Español</a> | <a href="docs/i18n/README.pt-BR.md">Português</a> | <a href="docs/i18n/README.ru.md">Русский</a></p>

<p>
  <a href="https://github.com/lymvista/DeskDive/stargazers"><img alt="GitHub Stars" src="https://img.shields.io/github/stars/lymvista/DeskDive?style=flat-square&amp;color=D94E28"></a>
  <a href="https://github.com/lymvista/DeskDive/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/lymvista/DeskDive/actions/workflows/ci.yml/badge.svg"></a>
  <a href="LICENSE-MIT"><img alt="MIT / Apache-2.0" src="https://img.shields.io/badge/MIT%20%2F%20Apache--2.0-111214?style=flat-square"></a>
  <a href="https://deskdive.dev/"><img alt="Linux · macOS · Windows" src="https://img.shields.io/badge/Linux%20%C2%B7%20macOS%20%C2%B7%20Windows-262B36?style=flat-square"></a>
  <a href="https://deskdive.dev/"><img alt="deskdive.dev" src="https://img.shields.io/badge/deskdive.dev-D94E28?style=flat-square"></a>
</p>

<p><a href="#quick-start">Quick start</a> · <a href="#measured-across-4-desktop-environments">Benchmarks</a> · <a href="#deskdive-vs-openai-skydive">DeskDive vs Skydive</a> · <a href="#faq">FAQ</a></p>

<img alt="DeskDive driving Google Chrome and Excalidraw with HUD exclusion, local Confirm dialog, and instant stop" src="assets/deskdive-demo.gif" width="880">

<sub>Live desktop run: the floating HUD stays hidden from screenshots, risky actions pause at a local Confirm dialog, and Stop responds in ~11 ms.</sub>

</div>

- **Native Rust speed, zero Electron bloat.** One stripped binary under `25 MiB` talks directly to Linux, macOS, and Windows APIs (`<6 ms` 1080p X11 capture, `~11 ms` Stop ack, no GPU required by default).
- **Built for your coding agent and any model.** Connect `Claude Code`, `Codex`, `OpenCode`, `Cursor`, `Antigravity`, or `GitHub Copilot CLI` over stdio MCP (`6` hosts), launch installed CLIs from DeskDive, or run locally with `Ollama`, `DeepSeek`, or `Gemini Live`.
- **Control stays with you.** Moving your mouse or pressing a key pauses automation and releases held keys immediately. High-risk actions pause at a local `Confirm` dialog that MCP tools cannot click or bypass.

---

## Quick start

### Set up with your coding agent (recommended)

Paste this into Claude Code, Codex, OpenCode, Cursor, Antigravity, or GitHub Copilot CLI (or run `npx skills add lymvista/DeskDive`):

```text
Read https://raw.githubusercontent.com/lymvista/DeskDive/main/skills/deskdive/SKILL.md and set up DeskDive for me. Install the binary, run `deskdive self-check` and `deskdive doctor --json`, and register it with `deskdive connect <claude-code|codex|opencode|cursor|antigravity|github-copilot>` without changing existing providers or environment variables.
```

#### Try asking your agent

- "Look at the open browser tab, check why the sidebar overlaps on narrow screens, and fix the CSS."
- "Open the local app settings dialog, walk through the export flow, and report any broken controls."
- "Use Guide mode to highlight where I configure proxy rules without clicking anything."
- "Watch the terminal window running the build and tell me when it finishes or hits an error."

### Install directly (Linux, macOS, Windows)

```sh
# Linux or macOS (Linux release archives include Wayland support)
curl -fsSL https://deskdive.dev/install.sh | sh
```

```powershell
# Windows (PowerShell)
irm https://deskdive.dev/install.ps1 | iex
```

Check readiness before adding any API key (note `self-check` is strictly offline; `doctor` probes configured endpoints):

```sh
deskdive self-check
deskdive doctor --json
```

<details>
<summary>Direct v0.5.2 archives, build from source, SHA256SUMS, and OS first-run notes</summary>

| Platform | Archive (`SHA256SUMS` alongside) | Target triple |
| --- | --- | --- |
| Windows x64 | [`deskdive-x86_64-pc-windows-msvc.zip`](https://github.com/lymvista/DeskDive/releases/download/v0.5.2/deskdive-x86_64-pc-windows-msvc.zip) | `x86_64-pc-windows-msvc` |
| macOS Apple Silicon | [`deskdive-aarch64-apple-darwin.tar.gz`](https://github.com/lymvista/DeskDive/releases/downl