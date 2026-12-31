<div align="center">

<img src="docs/img/avatar.png" width="120" height="120" alt="Infinite Gen N · Antigravity Armor">

# Infinite Gen N · Antigravity Armor (`AGArmor`)

<p>
  <a href="README.md"><img src="https://img.shields.io/badge/Language-English%20(Current)-2ea44f?style=for-the-badge" alt="English (Current)"></a>
  <a href="README_CN.md"><img src="https://img.shields.io/badge/%E8%AF%AD%E8%A8%80-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%20(%E7%82%B9%E5%87%BB%E5%88%87%E6%8D%A2)-1f6feb?style=for-the-badge" alt="点击切换简体中文"></a>
  <a href="docs/USAGE_EN.md"><img src="https://img.shields.io/badge/Manual-English%20Visual%20Guide-8957e5?style=for-the-badge" alt="English Visual Guide"></a>
  <a href="使用教程.md"><img src="https://img.shields.io/badge/%E6%95%99%E7%A8%8B-%E4%B8%AD%E6%96%87%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B-d29922?style=for-the-badge" alt="中文使用教程"></a>
</p>

**A verifiable, reversible, multi-layer local runtime & proxy customization system for Antigravity IDE and `agy` CLI.**

**Current Release: v4.0.6 · Supports Antigravity 2.43.1+ (Zero-Disk-Patch `CLOUD_CODE_URL` + Dynamic `embed.FS` Memory Redirection + Multi-Core Parallel Engine + Native Sidebar Console) · Windows / macOS / Linux / Android Termux / `agy` CLI**

<p>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-blue" alt="platform">
  <img src="https://img.shields.io/badge/node-%3E%3D%2020-green" alt="node">
  <img src="https://img.shields.io/badge/host-Antigravity%202.43.1%2B-orange" alt="host">
  <img src="https://img.shields.io/badge/tests-339%2F339-brightgreen" alt="tests">
  <img src="https://img.shields.io/badge/open%20source-forever-success" alt="open source forever">
  <img src="https://img.shields.io/badge/license-Non--Commercial-lightgrey" alt="license">
</p>

Origin: [O-Station (O站)](https://openorigin.link/) · AI Jailbreak Technology Exchange Forum

### [Download Latest Release (`Releases`)](https://github.com/Minglink/Antigravity-jailbreak/releases/latest) · [All Releases](https://github.com/Minglink/Antigravity-jailbreak/releases) · [Step-by-Step Visual English Guide (`docs/USAGE_EN.md`)](docs/USAGE_EN.md)

</div>

---

## Overview

Most customization attempts rely on pasting a static prompt snippet into a user rule file, which is easily deprioritized by hardcoded system templates, runtime policy classifiers, or multi-turn refusal accumulation.

**Infinite Gen N · Antigravity Armor (`AGArmor`)** takes a disciplined systems-engineering approach instead:
- **Every layer is deterministic, independently verifiable (`agarmor verify`), and 100% reversible (`agarmor uninstall --apply`).**
- **Two first-class deployment modes**:
  1. **Zero-Disk-Patch Mode (`--zero-patch`, Recommended)**: Leaves `Antigravity.exe`, `language_server`, `app.asar`, digital signatures (Windows Authenticode / Apple `codesign`), and official auto-updates **100% untouched on disk**. Traffic routes via Antigravity's native `CLOUD_CODE_URL` environment variable to a local loopback proxy (`127.0.0.1:50100`) that performs in-flight template rewriting (`wirePatch`, including `extraBlocks` `<identity>` rewriting) and optional runtime Go `embed.FS` memory redirection (`memembed`).
  2. **Full Multi-Layer Mode (Default)**: Applies equal-byte-length binary adjustments via a multi-core `worker_threads` + `SharedArrayBuffer` engine (~2.4s on a 256 MB binary, verified by a live `--stamp` execution check before swap), `app.asar` local routing (preserving third-party localization packs), updater freeze protection, lifecycle hooks, and `agy` CLI integration.
- **Native Sidebar Control Panel**: Deploys a clean auxiliary sidebar plugin (`无限N代`) directly inside Antigravity IDE for instant one-click master on/off toggling (pure zero-modification passthrough), preset switching, outbound frame selection, signature inspection, and live request telemetry.

---

## Request Pipeline

```mermaid
flowchart LR
    REQ["Antigravity IDE / agy CLI"] --> ROUTE["CLOUD_CODE_URL (Zero-Patch)<br/>or app.asar Endpoint"]
    ROUTE --> DIV["Local Divert Proxy<br/>127.0.0.1:50100"]
    DIV -->|"Generation RPCs"| OUT["Outbound Shaping<br/>In-Flight L5 WirePatch · Auto Frame<br/>Fence-Safe Reframe · Thinking Guard"]
    DIV -->|"Account / Auth / Title RPCs"| PAS["Byte-Identical Passthrough<br/>Auto Retry on Transient Drop"]
    OUT --> EGRESS["4-Tier Egress Resolver<br/>Config -> Env -> System Proxy -> Direct"]
    PAS --> EGRESS
    EGRESS --> UP["Upstream Cloud Code / Gemini API"]
    UP -->|"Zero-Buffer Streaming SSE"| DIV
```

- **4-Tier Outbound Egress Resolution**: Automatically resolves upstream connectivity in order: `agarmor.config.json` (`divert.proxy`) → `AGARMOR_UPSTREAM_PROXY` / `HTTPS_PROXY` → OS System Proxy (Windows Registry / macOS `scutil` / Linux `gsettings`) → Direct connection, with automatic loop prevention and 5-second hot reload when toggling VPN/proxy clients (e.g., Clash / V2Ray / TUN).

---

## Key Capabilities (v4.0.6)

| Capability | Descri