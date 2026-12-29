<div align="center">

<p>
  <strong>English</strong> ·
  <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="./README.zh-TW.md">繁體中文</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.ko.md">한국어</a> ·
  <a href="./README.de.md">Deutsch</a> ·
  <a href="./README.es.md">Español</a> ·
  <a href="./README.fr.md">Français</a>
</p>

<img src="./packaging/assets/logo.svg" width="68" height="68" alt="Dive Makeup Logo" />

<h1>Dive Makeup</h1>

<p>
  <strong>Say it, watch it happen.</strong><br />
  An open-source AI companion for your desktop. It sees your screen, then points the way or does it for you.<br />
  <sub>macOS · Windows · Linux · native pure Go, about 30 MB of RAM, no Electron</sub>
</p>

<p>
  <a href="https://dive.makeup"><img src="https://img.shields.io/badge/Website-dive.makeup-121418?style=flat-square&labelColor=f6f5f2" alt="Website" /></a>
  <a href="https://github.com/web-casa/divemakeup/releases"><img src="https://img.shields.io/github/v/release/web-casa/divemakeup?style=flat-square&label=Release&labelColor=f6f5f2&color=121418" alt="Latest Release" /></a>
  <a href="https://github.com/web-casa/divemakeup/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/web-casa/divemakeup/ci.yml?branch=main&style=flat-square&label=CI&labelColor=f6f5f2" alt="CI Status" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-121418?style=flat-square&labelColor=f6f5f2" alt="Apache-2.0 License" /></a>
</p>

<p>
  <a href="https://www.aat.ee/projects/dive-makeup" target="_blank" rel="noopener" title="aat.ee Top 1 Daily Winner"><picture><source media="(prefers-color-scheme: dark)" srcset="https://www.aat.ee/images/badges/top1-dark.svg" /><img src="https://www.aat.ee/images/badges/top1-light.svg" alt="aat.ee Top 1 Daily Winner" height="44" /></picture></a>&nbsp;&nbsp;<a href="https://hicyou.com" target="_blank" rel="dofollow" title="Featured on HiCyou"><picture><source media="(prefers-color-scheme: dark)" srcset="https://hicyou.com/badge/featured-dark.svg" /><img src="https://hicyou.com/badge/featured-light.svg" alt="Featured on HiCyou" height="44" /></picture></a>
</p>

<p>
  <a href="#just-say-it">Just say it</a> ·
  <a href="#two-ways-to-help">Two ways to help</a> ·
  <a href="#downloads">Downloads</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="https://dive.makeup">Website</a> ·
  <a href="https://dive.makeup/skills">Skills</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/readme/en/hero-dark.webp" />
  <img src="./docs/assets/readme/en/hero-light.webp" width="100%" alt="The floating island hearing a request, thinking and working, next to Quick Settings" />
</picture>

</div>

> [!NOTE]
> **Official Sources Only**: **[dive.makeup](https://dive.makeup)** and **[github.com/web-casa/divemakeup](https://github.com/web-casa/divemakeup)** are the only official channels. Domains like `divemakeup.cn` or `divemakeup.com` are **not** affiliated with us. Always verify `SHA256SUMS.txt`.

## Just say it

| You say | It does |
| :--- | :--- |
| “Tell Grace that Tuesday at 10 works” | Opens the email and writes the reply. Sending is up to you. |
| “Find a video on repotting a monstera” | Opens the browser, searches and plays it |
| “Book physio for Thursday at 3:30” | Picks the slot, fills the form, **asks before paying** |
| “Put the receipts in Downloads into one folder” | Creates the folder and moves them in |
| “The text is too small. How do I make it bigger?” | Circles the slider on screen. You drag it. |
| “Delete the old screenshots in Downloads” | Finds and selects them, **asks before deleting** |

<sub>Examples in “AI Auto”, the default in direct downloads. How well it goes depends on your model and on what is on screen.</sub>

## Two ways to help

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/readme/en/ways-dark.webp" />
  <img src="./docs/assets/readme/en/ways-light.webp" width="100%" alt="The first-run choice beside guide mode marking mistakes on a practice poster" />
</picture>

- **Do it for me** — it clicks and types for you. Except in Full Auto, it asks first for terminal commands, payments and deletions.
- **Just show me** — it circles the spot and explains each step while you keep the mouse and keyboard. 14 signed desktop skills give you something to practise.

## Safe to hand over

- **It sees only the screen you authorize.** API keys stay in your system’s credential store.
- **Four safety modes:** Full Auto (never asks; meant for virtual machines), AI Auto, Approval and Read-Only. Approvals appear in a window run by a separate process.
- **Stop any time:** press `Esc`, type or click, and control is back within 15 ms.
- **Undo and replay:** reversible actions undo in one click without calling a model, and the latest task can be replayed step by step.

<details>
<summary><strong>Security architecture and design records</strong></summary>

Dive Makeup 