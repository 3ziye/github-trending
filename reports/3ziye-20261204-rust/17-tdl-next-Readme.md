<div align="center">
  <img src="docs/assets/img/logo.png" width="120" alt="tdl-next logo">
  <h1>tdl-next</h1>
  <p><b>Fast, resumable Telegram media transfers from your terminal.</b><br>
  Download, upload, forward, export, and stream with <code>tdln</code>, a Rust rewrite of <a href="https://github.com/iyear/tdl">tdl</a>.</p>
  <p>
    <a href="https://github.com/beautifulrem/tdl-next/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/beautifulrem/tdl-next/ci.yml?branch=main&style=flat-square&label=CI" alt="CI"></a>
    <a href="https://github.com/beautifulrem/tdl-next/releases/latest"><img src="https://img.shields.io/github/v/release/beautifulrem/tdl-next?style=flat-square&color=blue" alt="Release"></a>
    <a href="https://www.npmjs.com/package/tdl-next"><img src="https://img.shields.io/npm/v/tdl-next?style=flat-square&color=cb3837" alt="npm"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-green?style=flat-square" alt="License: AGPL-3.0-only"></a>
  </p>
  <p>
    <b>English</b> · <a href="README_zh.md">简体中文</a> · <a href="docs/README.md">Docs</a> · <a href="CHANGELOG.md">Changelog</a> · <a href="https://linux.do">LINUX DO</a>
  </p>
  <img src="docs/assets/demo/tui.gif" width="100%" alt="tdln tui: the startup banner, queueing three wallpapers from the Chats view, live progress in Transfers, the Network throughput chart, Accounts, History, and the keyboard overlay">
  <p><sub>A real <code>tdln tui</code> session, recorded against the offline mock Telegram cluster from the test suite.</sub></p>
</div>

## Why tdl-next

[iyear/tdl](https://github.com/iyear/tdl) made Telegram downloads scriptable. tdl-next keeps its command shape and rebuilds the engine in Rust: every data center gets its own pool of media connections, progress is saved per chunk in SQLite so a killed process resumes where it stopped, and the same engine drives a scriptable CLI and a fullscreen TUI. It installs next to Go `tdl` without sharing a single path or variable.

## Highlights

- **Parallel multi-DC transfers.** Dedicated media lanes per data center, with concurrency that backs off on flood waits and recovers on its own.
- **Crash-safe resume.** Chunk-level progress in SQLite WAL; an interrupted download refetches only the chunks it never wrote.
- **Two front ends, one engine.** Inline progress and receipts in the shell, `--json` / `--jsonl` and fixed exit codes for scripts, and a six-view [fullscreen TUI](docs/tui.md).
- **Streaming without downloading.** `tdln dl --serve` puts allowlisted media on `127.0.0.1` with token auth and byte-range seeking for `mpv` or VLC.
- **Filters and safe filenames.** Select by extension, MIME prefix, and size, route uploads into forum topics, and name files with [templates](docs/filtering-and-templates.md) that cannot escape the target folder.
- **Secrets stay out of the database.** Auth keys live in the OS keychain or an `Argon2id` + `ChaCha20-Poly1305` vault, never in SQLite.

## Install

```sh
# macOS and Linux (checks SHA-256 against the release checksums; no root needed)
curl -fsSL https://raw.githubusercontent.com/beautifulrem/tdl-next/main/scripts/install.sh | sh

# Windows (PowerShell)
irm https://raw.githubusercontent.com/beautifulrem/tdl-next/main/scripts/install.ps1 | iex

# npm, pnpm, or bun (or run once with: npx tdl-next)
npm install -g tdl-next
```

<details>
<summary><b>Cargo</b></summary>

Rust 1.96 or newer. Add `--no-default-features` for a minimal headless build without the TUI and `--serve`.

```sh
cargo install --git https://github.com/beautifulrem/tdl-next.git tdl-cli --locked
```

</details>

<details>
<summary><b>Docker</b></summary>

```sh
docker run --rm -it \
  -e TDLN_VAULT_PASSPHRASE="change-me" \
  -v "$HOME/.tdl-next:/data" \
  -v "$PWD/downloads:/downloads" \
  ghcr.io/beautifulrem/tdl-next:latest doctor
```

</details>

Prebuilt archives, provenance checks, proxies, and shell completions are in [docs/installation.md](docs/installation.md).

## Quick start

<img src="docs/assets/demo/cli.gif" width="100%" alt="tdln version drawing its banner, tdln chat ls listing five chats, and tdln dl downloading three files with live progress and a receipt">

```sh
# 1. Sign in: import Telegram Desktop, scan a QR code, or use a login code
tdln login -T desktop
tdln login -T qr

# 2. Download a message or a whole album
tdln dl -u https://t.me/telegram/458 -d ./downloads --group

# 3. Export a chat, then fetch its videos up to 500 MiB, resuming anything unfinished
tdln chat export -c @telegram -T last -i 200 -o tdln-export.json
tdln dl -f tdln-export.json -d ./downloads --mime video/ --max-size 524288000 --continue --skip-same

# 4. Stream to a local player instead of downloading first
tdln dl -u https://t.me/telegram/459 --serve --port 8080

# 5. Upload photos as albums, forward a post, or open the TUI
tdln up -p ./photos -c me --photo --group
tdln fwd --from https://t.me/telegram/458 --to me
tdln tui
```
