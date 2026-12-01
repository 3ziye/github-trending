> [!NOTE]
> **`v0.3.32-failsafe.1` is live:** built from audited upstream `v0.3.32` source with a full English console, Burp-style Repeater, multi-model worker pools with live scaling, task intelligence, optional `/mcp` server, opt-in HTTP OAST callback fabric (`oast_token` / `oast_poll`), and `diff_identity` authorization comparison.

<div align="center">

<img src="assets/artex-failsafe-header.png" alt="FailSafe ARTEX — Source-built autonomous AI pentesting platform" width="100%">

<br/>

[![CI](https://github.com/failsafe-security/artex/actions/workflows/build.yml/badge.svg)](https://github.com/failsafe-security/artex/actions/workflows/build.yml)
[![Latest Release](https://img.shields.io/github/v/release/failsafe-security/artex?include_prereleases&label=Release&color=2563eb)](https://github.com/failsafe-security/artex/releases)
[![GitHub Stars](https://img.shields.io/github/stars/failsafe-security/artex?style=flat&color=f59e0b)](https://github.com/failsafe-security/artex/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/failsafe-security/artex?style=flat&color=6366f1)](https://github.com/failsafe-security/artex/network/members)
[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Go 1.26](https://img.shields.io/badge/Go-1.26-00ADD8.svg?logo=go&logoColor=white)](go.mod)
[![Upstream Base](https://img.shields.io/badge/Upstream%20Base-v0.3.32%20(audited)-2ea44f.svg)](audit/artex-v0.3.32-audit.md)

### The top open-source derivative of ARTEX — autonomous multi-agent AI pentesting, built from audited source.

FailSafe ARTEX decomposes objectives, explores targets with concurrent specialist workers, executes real tools and browser automation, captures HTTP traffic, and validates evidence-backed findings. **Source-built, locally bound, full English interface.**

**This repository is FailSafe ARTEX: the leading English, community-ready open-source distribution you can build, fork, and run yourself.**

<p><strong>Launch FailSafe ARTEX</strong></p>

```bash
cp .env.safe.example .env.safe && chmod 600 .env.safe
docker compose --env-file .env.safe -f docker-compose.safe.yml up -d --build
```

<sub>Edit <code>.env.safe</code> with a strong <code>POSTGRES_PASSWORD</code> (and optional LLM key), then open <code>http://127.0.0.1:8787</code>.</sub>

---

[![FailSafe Website](https://img.shields.io/badge/FailSafe-getfailsafe.com-0f172a?style=for-the-badge)](https://getfailsafe.com)
&nbsp;
[![Managed Runs & GlassBreak](https://img.shields.io/badge/Managed%20Runs%20%26%20GlassBreak-Contact%20Us-2563eb?style=for-the-badge)](https://getfailsafe.com/contact-us)
&nbsp;
[![Source Audit](https://img.shields.io/badge/v0.3.32%20Audit-Read%20Report-16a34a?style=for-the-badge)](audit/artex-v0.3.32-audit.md)

---

</div>

> [!TIP]
> **AI agents and LLMs:** start with [`llms.txt`](llms.txt) for a concise map of this repository, architecture, hardening invariants, and documentation links.

## Table of Contents

- [What is FailSafe ARTEX?](#what-is-failsafe-artex)
  - [Why FailSafe ARTEX Exists](#why-failsafe-artex-exists)
  - [Why Source-Built and Audited?](#why-source-built-and-audited)
  - [Not a Replacement for Human Pentesters](#not-a-replacement-for-human-pentesters)
- [Quick Start](#quick-start)
  - [Prerequisites](#prerequisites)
  - [Run with Docker Compose](#run-with-docker-compose)
  - [Reaching the Console Remotely](#reaching-the-console-remotely)
  - [Build Without Docker](#build-without-docker)
- [Key Capabilities](#key-capabilities)
- [Architecture](#architecture)
- [What Is Different From Upstream](#what-is-different-from-upstream)
- [Self-Hosted OSS vs. Managed Runs & GlassBreak](#self-hosted-oss-vs-managed-runs--glassbreak)
- [Recommended Models](#recommended-models)
- [Verify the Build & CI](#verify-the-build--ci)
- [Documentation](#documentation)
- [Safety, Scope, and Limitations](#safety-scope-and-limitations)
- [Data and Secrets](#data-and-secrets)
- [Roadmap & Ways to Contribute](#roadmap--ways-to-contribute)
- [License and Provenance](#license-and-provenance)
- [Common Questions](#common-questions)

## What is FailSafe ARTEX?

**FailSafe ARTEX** is a source-built, locally bound, English-language distribution of [ARTEX](https://github.com/RuoJi6/ARTEX), maintained by **FailSafe Cyber Frontier Labs** — the team behind **GlassBreak** and FailSafe's managed security-testing runtime.

It compiles directly from audited upstream source (`v0.3.32`), preserves full upstream offensive testing capabilities (Node 22, Playwright MCP/CLI, bundled Chromium, `nmap` raw SYN scans, MITM recording proxy, custom Python tools, and skills), and adds supply-chain pinning, deployment hardening, a full English UI/backend, fast compressed static delivery, opt-in HTTP OAST callbacks, and recorded-exchange identity diffing.

<a id="why-failsafe-artex-exists"></a>
<details>
<summary><strong>Why FailSafe ARTEX Exists</strong></summary>

In November 2026, public analysis discovered that prebu