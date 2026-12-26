<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/freefall-logo-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/freefall-logo-light.png">
    <img src="assets/freefall-logo-light.png" alt="Freefall" width="320">
  </picture>
</h1>

<p align="center">
  <a href="https://github.com/walidboulanouar/freefall/actions/workflows/ci.yml?query=branch%3Amain+event%3Apush"><img src="https://github.com/walidboulanouar/freefall/actions/workflows/ci.yml/badge.svg?branch=main&amp;event=push" alt="CI on main"></a>
  <a href="https://github.com/walidboulanouar/freefall/releases/latest"><img src="https://img.shields.io/github/v/release/walidboulanouar/freefall?label=release" alt="Latest release"></a>
  <a href="https://github.com/walidboulanouar/freefall/releases"><img src="https://img.shields.io/github/downloads/walidboulanouar/freefall/total?label=downloads" alt="Downloads of all releases"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/walidboulanouar/freefall" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-black?logo=apple" alt="macOS 14 or later">
  <a href="https://github.com/walidboulanouar/freefall/releases"><img src="https://img.shields.io/badge/Windows-preview-0078D4" alt="Windows preview"></a>
  <a href="https://github.com/walidboulanouar/freefall/releases"><img src="https://img.shields.io/badge/Linux-preview-555555" alt="Linux preview"></a>
</p>

<p align="center"><b>The #1 open-source alternative to OpenAI Skydive. Talk, it clicks.</b></p>

<p align="center">
  <img src="assets/freefall-hook-talk-small.gif" alt="Freefall in motion: you say what you want, and the Freefall companion flies to the right spot on screen and does it." width="420">
</p>

Freefall is a voice and screen agent for Mac, Windows and Linux (Windows and Linux in preview) that works with any model: OpenAI, Anthropic, Google Gemini, OpenRouter or a model running on your own machine. It streams your screen and your voice, starts acting while you are still talking, and hands quick judgments to a fast decision model so the big model only plans.

> **Official links**
> - Website: [freefall.run](https://freefall.run), the only Freefall website we own.
> - Code: [https://github.com/walidboulanouar/freefall](https://github.com/walidboulanouar/freefall). Downloads: only from its [Releases page](https://github.com/walidboulanouar/freefall/releases).
> - Not ours: freefall.site, freefall.sh, freefallcheck.com and look-alike repos such as github.com/hawerjamon/freefall. Do not download from them or trust them.

## Install

> **Security, official downloads:** the only official downloads are the release assets at [https://github.com/walidboulanouar/freefall/releases](https://github.com/walidboulanouar/freefall/releases), the one-line installer from [https://walidboulanouar.github.io/freefall](https://walidboulanouar.github.io/freefall/) (the `install.sh` command below) or [freefall.run](https://freefall.run), and the other install commands in this README. Other repos or sites that use the Freefall name are not maintained by us. Every release file is built in CI and comes with `SHA256SUMS` and an SBOM: check each download against the release's `SHA256SUMS` before you install it ([how](#check-a-download)). Copies of this README elsewhere may point to other files: report a look-alike repo or site in [an issue](https://github.com/walidboulanouar/freefall/issues).

Version 0.3.0 (17 Dec 2026) ships for Mac, Windows and Linux. Mac: macOS 14 or later on Apple silicon; Intel Macs are not supported ([see below](#intel-mac)). Windows and Linux are in preview: a Windows MSI (not signed yet) and a Linux AppImage are on the [releases page](https://github.com/walidboulanouar/freefall/releases/latest).

<p>
  <a href="https://github.com/walidboulanouar/freefall/releases/latest/download/Freefall-macOS.dmg"><img src="https://img.shields.io/badge/Download-Freefall%20for%20macOS-black?style=for-the-badge&logo=apple" alt="Download Freefall for macOS (DMG)"></a>
</p>

<p align="center">
  <sub>Special thanks to</sub><br>
  <a href="https://looot.ai/?utm_source=freefall&utm_medium=readme&utm_campaign=sponsor&utm_content=readme-top">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/sponsors/looot-banner-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="assets/sponsors/looot-banner-light.png">
      <img src="assets/sponsors/looot-banner-light.png" width="640" alt="looot: Give your agent a wallet. 4,500+ APIs to spend it on. Start with $2 free.">
    </picture>
  </a><br>
  <a href="https://github.com/loootai/looot">Star looot on GitHub</a>
</p>

One line in Terminal (checks the SHA-256 before it installs anything, no sudo):

```bash
curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh
```

Homebrew is not published yet. Use the one-line installer or the DMG above.

From source (needs th