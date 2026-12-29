<p align="center">
  <img src="docs/images/logo.png" alt="agy-byom logo" width="128" height="128" />
</p>

<h1 align="center">AGY-BYOM</h1>

<p align="center">
  <strong>Bring your own model to Google Antigravity.</strong><br />
  Use your <strong>ChatGPT subscription</strong> (Free, Plus, Pro), <strong>Kiro</strong>, <strong>Anthropic</strong>, any <strong>OpenAI- or Anthropic-compatible API</strong>, <strong>Ollama</strong> and <strong>LM Studio</strong> in <strong>Google Antigravity</strong>'s model picker, Orchestrator, Executor and <code>/swarm</code>, on the App, IDE and CLI.
</p>

<p align="center">
  <a href="https://github.com/minhdevtry/agy-byom/actions/workflows/ci.yml"><img src="https://github.com/minhdevtry/agy-byom/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="https://github.com/minhdevtry/agy-byom/releases/latest"><img src="https://img.shields.io/github/v/release/minhdevtry/agy-byom?sort=semver" alt="Latest release" /></a>
  <a href="https://www.npmjs.com/package/agy-byom"><img src="https://img.shields.io/npm/v/agy-byom?logo=npm" alt="npm version" /></a>
  <a href="go.mod"><img src="https://img.shields.io/github/go-mod/go-version/minhdevtry/agy-byom?logo=go" alt="Go version" /></a>
  <img src="https://img.shields.io/badge/platforms-Linux%20%7C%20macOS%20%7C%20Windows-lightgrey.svg" alt="Platforms: Linux, macOS, Windows" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <a href="#build-from-source--contributing"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs welcome" /></a>
  <a href="https://github.com/minhdevtry/agy-byom/graphs/contributors"><img src="https://img.shields.io/github/contributors/minhdevtry/agy-byom" alt="Contributors" /></a>
  <a href="https://github.com/minhdevtry/agy-byom/stargazers"><img src="https://img.shields.io/github/stars/minhdevtry/agy-byom?style=social" alt="GitHub stars" /></a>
</p>

<p align="center">
  <strong>English</strong> ·
  <a href="README.vi.md">Tiếng Việt</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="LLM_GUIDE.md">For LLMs / AI agents</a>
</p>

<p align="center">
  <a href="#install-in-one-command">Install</a> ·
  <a href="#what-it-does">What it does</a> ·
  <a href="#why-agy-byom">Why</a> ·
  <a href="#unlock-orchestrator-and-swarm">Orchestrator &amp; /swarm</a> ·
  <a href="#quickstart">Quickstart</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#common-questions">FAQ</a> ·
  <a href="#account-safety-and-antigravity-terms">Security</a> ·
  <a href="#build-from-source--contributing">Contributing</a>
</p>

---

## Install in one command

**Any OS with Node.js 18+** (recommended):

```bash
npx -y agy-byom@latest install
```

**Linux / macOS** (no Node.js needed):

```bash
curl -fsSL https://raw.githubusercontent.com/minhdevtry/agy-byom/main/get.sh | bash
```

**Windows** (recommended with Node.js 18+ — use `npx.cmd` so PowerShell does not block `npx.ps1` under `ExecutionPolicy`; works in both PowerShell and Command Prompt; AI agents pass `--no-restart`):

```powershell
npx.cmd -y agy-byom@latest install
```

Fallback if Node.js is unavailable (zero `.ps1`; Windows 11 Smart App Control may still block unsigned `agy-byom.exe` until releases are Authenticode-signed; see [CROSS_PLATFORM.md](docs/CROSS_PLATFORM.md#windows)):

```cmd
curl.exe -fsSL https://raw.githubusercontent.com/minhdevtry/agy-byom/main/get.cmd -o "%TEMP%\agy-byom-get.cmd" && "%TEMP%\agy-byom-get.cmd"
```

```powershell
curl.exe -fsSL https://raw.githubusercontent.com/minhdevtry/agy-byom/main/get.cmd -o "$env:TEMP\agy-byom-get.cmd"; if ($?) { & "$env:TEMP\agy-byom-get.cmd" }
```

Downloads the release for your OS, **verifies its SHA-256**, sets up the background service and the Antigravity integration, and installs the plugin. **The npm installer also puts `agy-byom` on your PATH and reloads a running Antigravity for you** (`--no-restart` skips the reload). Run it again to update; your config is kept. Something off? `agy-byom verify`, then `agy-byom fix`, then `agy-byom report`.

[Privacy policy](PRIVACY.md) · [Code signing policy](docs/CODE_SIGNING.md)

Windows releases are not signed yet; SignPath is reviewing our setup. Once signing is active: Free code signing provided by [SignPath.io](https://about.signpath.io), certificate by [SignPath Foundation](https://signpath.org).

## What it does

**agy-byom is an independent Antigravity plugin backed by a local gateway for the App, IDE and CLI.** Connect local models or your own provider accounts, including ChatGPT, Kiro, Anthropic and OpenAI-compatible endpoints. The gateway changes endpoint settings and model listings without patching Google binaries. It listens on `127.0.0.1:24180` by default and forwards requests to the selected services.

<p align="center">
  <img src="docs/images/byom-studio-models-hero.jpg" alt="Antigravity model picker with brand icons and MiniMax M3.1 Flash thinking efforts on the left, alongside BYOM S