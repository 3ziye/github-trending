<div align="center">

# 🛡️ ARTEX Ultra

### Autonomous pentesting · Self-defending runtime · Fully auditable

**A self-defending security agent platform** (Go backend + Next.js frontend): LLM multi-agent penetration testing, wrapped in a policy gate that explains and audits every tool call.

<br>

[![Follow on X](https://img.shields.io/badge/Follow-@dahaozi130-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/dahaozi130)
[![GitHub](https://img.shields.io/github/stars/markmini1234/ARTEX-Ultra?style=for-the-badge&logo=github&color=181717)](https://github.com/markmini1234/ARTEX-Ultra)
[![license: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue?style=for-the-badge)](LICENSE)

<br>

English · [한국어](README.ko.md) · [中文](README.zh.md) · [Español](README.es.md) · [日本語](README.ja.md)

<sub>

[![ci](https://github.com/markmini1234/ARTEX-Ultra/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/markmini1234/ARTEX-Ultra/actions/workflows/ci.yml)
[![detections](https://github.com/markmini1234/ARTEX-Ultra/actions/workflows/detections.yml/badge.svg?branch=main)](https://github.com/markmini1234/ARTEX-Ultra/actions/workflows/detections.yml)
[![web](https://github.com/markmini1234/ARTEX-Ultra/actions/workflows/web.yml/badge.svg?branch=main)](https://github.com/markmini1234/ARTEX-Ultra/actions/workflows/web.yml)

</sub>

<br>

<img src="screenshots/en/dashboard.png" alt="ARTEX Ultra dashboard" width="900">

<sub>Multi-agent pentest · runtime guard · threat intel · hash-chained audit — one Go binary.</sub>

</div>

---

ARTEX Ultra runs an LLM multi-agent penetration test end to end — goal decomposition, real tool execution, asset and finding graphs — and then turns the same runtime into a defended one: every tool call passes a policy gate, untrusted content is never treated as instructions, and detection rules and threat indicators are versioned, reviewed and approved before they can influence a run.

> **Language.** The UI and generated output default to English and **can be switched to Korean, Chinese, Spanish or Japanese in Settings (System → Settings → Display language)**. Changing the language also changes the language of agent-generated reports, summaries and chat replies.

---

> ## 🚨 Security & misuse warning — read this first
>
> **This repository is published for use only within authorized environments, and only to build defensive and detection capabilities.**
>
> ARTEX is an autonomous offensive tool powerful enough to carry an attack from reconnaissance through intrusion to data exfiltration with little human involvement, so the harm from misuse is correspondingly large. In October 2026, several Korean news outlets reported that investigators had found indications the upstream ARTEX was used in personal-data breaches targeting Korean financial institutions; the related investigation is ongoing. This global edition is not published to help attackers. Its purpose is to help defenders understand how such autonomous AI attacks work and build the capability to detect and block them.
>
> - **Unauthorized use is a crime in itself.** Do not run any scanning, probing, or exploitation against systems you do not own or for which you lack explicit written authorization. In the Republic of Korea, unauthorized intrusion into an information and communications network violates the Network Act, and the Personal Information Protection Act also applies where personal data is involved.
> - **Do not target live services or other parties' assets.** Verify only in learning, research, and locally isolated environments you own (deliberately vulnerable targets such as OWASP Juice Shop or DVWA).
> - **Read it from a defender's point of view.** This repository also compiles defensive and detection material, such as detection signatures and hardening checklists, for autonomous AI attacks. → **[Defense & Detection Guide](docs/defense-en.md)** (also in [Korean](docs/defense-ko.md))
>
> If you do not agree to this warning and to the [usage restrictions and disclaimer](#license-and-disclaimer) below, do not download or use this repository.

---

> **Lineage.** ARTEX Ultra is built on the Chinese open-source project [Autumn-27/ARTEX](https://github.com/Autumn-27/ARTEX) (AGPL-3.0) by way of the [jiwoochris/artex-global](https://github.com/jiwoochris/artex-global) English edition, and keeps the same license. The upstream agent engine is unchanged; Ultra adds a security-evolution layer on top of it (see ["What Ultra adds"](#what-ultra-adds)).

ARTEX is a system in which several LLM-driven agents autonomously run a penetration test: they **break goals down on their own, execute real tools, and accumulate discovered assets and vulnerabilities into a graph** as they go. A single Go binary ships with the Next.js frontend embedded, and all data is stored in PostgreSQL.

Ultra keeps that engine and hardens the surrounding runtime. The threat model is not only "the target may be vulnerable" but "the target may b