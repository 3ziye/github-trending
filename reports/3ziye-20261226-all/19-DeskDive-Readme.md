<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/deskdive-logo-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/deskdive-logo-light.png">
  <img alt="DeskDive" src="assets/deskdive-logo-light.png" width="300">
</picture>

# DeskDive

**Give any AI model or coding agent native desktop eyes and hands on Linux, macOS, and Windows.**
**One stripped Rust binary (`<= 21 MiB`). Any model. Physical input pauses automation and local Confirm stays outside MCP.**

<sub>Upgrading from v0.4? Read the <a href="https://deskdive.dev/notes/v0-5-architecture/">v0.5.0 upgrade and architecture note</a>.</sub>

<p>
  <strong>English</strong> |
  <a href="README.zh-CN.md">简体中文</a> |
  <a href="docs/i18n/README.de.md">Deutsch</a> |
  <a href="docs/i18n/README.ja.md">日本語</a> |
  <a href="docs/i18n/README.ko.md">한국어</a> |
  <a href="docs/i18n/README.es.md">Español</a> |
  <a href="docs/i18n/README.pt-BR.md">Português</a> |
  <a href="docs/i18n/README.ru.md">Русский</a>
</p>

<p>
  <a href="https://github.com/lymvista/DeskDive/stargazers"><img alt="GitHub Stars" src="https://img.shields.io/github/stars/lymvista/DeskDive?style=flat-square&amp;color=D94E28"></a>
  <a href="https://github.com/lymvista/DeskDive/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/lymvista/DeskDive/actions/workflows/ci.yml/badge.svg"></a>
  <a href="Cargo.toml"><img alt="Rust" src="https://img.shields.io/badge/Rust-111214?style=flat-square&amp;logo=rust&amp;logoColor=white"></a>
  <a href="LICENSE-MIT"><img alt="MIT / Apache-2.0" src="https://img.shields.io/badge/MIT%20%2F%20Apache--2.0-111214?style=flat-square"></a>
  <a href="https://deskdive.dev/"><img alt="Linux · macOS · Windows" src="https://img.shields.io/badge/Linux%20%C2%B7%20macOS%20%C2%B7%20Windows-262B36?style=flat-square"></a>
  <a href="https://deskdive.dev/"><img alt="deskdive.dev" src="https://img.shields.io/badge/deskdive.dev-D94E28?style=flat-square"></a>
</p>
<p>
  <a href="https://deskdive.dev/mcp-coding-agents/"><img alt="MCP" src="https://img.shields.io/badge/MCP-D94E28?style=flat-square"></a>
  <a href="skills/deskdive/SKILL.md"><img alt="Claude Code" src="https://img.shields.io/badge/Claude%20Code-1F242D?style=flat-square&amp;logo=anthropic&amp;logoColor=white"></a>
  <a href="skills/deskdive/SKILL.md"><img alt="Codex" src="https://img.shields.io/badge/Codex-1F242D?style=flat-square"></a>
  <a href="skills/deskdive/SKILL.md"><img alt="Cursor" src="https://img.shields.io/badge/Cursor-1F242D?style=flat-square"></a>
  <a href="skills/deskdive/SKILL.md"><img alt="OpenCode" src="https://img.shields.io/badge/OpenCode-1F242D?style=flat-square"></a>
  <a href="skills/deskdive/SKILL.md"><img alt="Copilot" src="https://img.shields.io/badge/Copilot-1F242D?style=flat-square&amp;logo=githubcopilot&amp;logoColor=white"></a>
  <a href="skills/deskdive/SKILL.md"><img alt="Antigravity" src="https://img.shields.io/badge/Antigravity-1F242D?style=flat-square"></a>
  <a href="docs/configuration.md"><img alt="Ollama" src="https://img.shields.io/badge/Ollama-1F242D?style=flat-square&amp;logo=ollama&amp;logoColor=white"></a>
  <a href="docs/configuration.md"><img alt="DeepSeek" src="https://img.shields.io/badge/DeepSeek-1F242D?style=flat-square"></a>
  <a href="docs/configuration.md"><img alt="Gemini" src="https://img.shields.io/badge/Gemini-1F242D?style=flat-square&amp;logo=googlegemini&amp;logoColor=white"></a>
</p>

<p><sub><strong>Official site &amp; downloads ONLY:</strong> <a href="https://deskdive.dev/">deskdive.dev</a> and <a href="https://github.com/lymvista/DeskDive/releases">GitHub Releases</a>. <code>deskdive.org</code> is an unofficial third-party site not affiliated with DeskDive.</sub></p>

<img alt="DeskDive driving Google Chrome and Excalidraw with click-through HUD exclusion, local Confirm gate, and instant stop" src="assets/deskdive-demo.gif" width="880">

<sub>Live X11 run: click-through HUD excluded from frames, canvas reset held at local <code>Confirm action?</code>, Stop ack in <code>10.74 ms</code>, Cancel ack in <code>15.89 ms</code>.</sub>

</div>

- **Human hands outrank ordinary automation.** Physical mouse or keyboard input pauses runs and releases held keys. Built-in `Confirm` cards require a local desktop click unreachable from any MCP tool.
- **Native OS daemon, zero browser runtime.** Talks directly to `MIT-SHM`, `ScreenShot2`, `ScreenCaptureKit`, and `Win32` with click-through HUD overlays and zero CUDA required by default.
- **Attach to your existing agent, or run standalone.** Plug DeskDive into 6 coding agents over stdio MCP, launch installed foreground agent CLIs, or run offline with local `Ollama`.

---

## Quick start

### Set up with your coding agent (recommended)

Paste this into Claude Code, Codex, OpenCode, Cursor, Antigravity, or GitHub Copilot CLI (or run `npx skills add lymvista/DeskDive`):

```text
Read https://raw.githubusercontent.com/lymvista/DeskDive/main/skills/deskdive/S