<p align="center">
  <a href="https://rustanything.ai/">
    <img src="docs/assets/logo.png" width="140" height="140" alt="The Rust Anything crab">
  </a>
</p>

<h1 align="center">Rust Anything</h1>

<p align="center"><b>Port your app to Rust with your coding agent, and prove the port still behaves the same. Free and open source, runs on your machine, no account.</b></p>

<p align="center">
<a href="https://crates.io/crates/rust-anything"><img src="https://img.shields.io/crates/v/rust-anything?style=flat&colorA=111111&colorB=b34a1a&label=crates.io" alt="crates.io version"></a>
<a href="https://www.npmjs.com/package/rust-anything"><img src="https://img.shields.io/npm/v/rust-anything?style=flat&colorA=111111&colorB=b34a1a&label=npm" alt="npm version"></a>
<a href="https://github.com/erkamyaman/rust-anything/stargazers"><img src="https://img.shields.io/github/stars/erkamyaman/rust-anything?style=flat&colorA=111111&colorB=b34a1a&label=stars" alt="GitHub stars"></a>
<a href="https://discord.gg/FXhUEA8eBR"><img src="https://img.shields.io/badge/discord-join-111111?style=flat&colorA=111111&colorB=b34a1a" alt="Discord"></a>
<a href="#license"><img src="https://img.shields.io/badge/license-MIT-111111?style=flat&colorA=111111&colorB=b34a1a" alt="MIT license"></a>
<a href="https://rustanything.ai/"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Frustanything.ai%2Fbadge-downloads.json&style=flat" alt="Total downloads, crates.io and npm"></a>
<a href="https://crates.io/crates/rust-anything"><img src="https://img.shields.io/crates/d/rust-anything?style=flat&colorA=111111&colorB=b34a1a&label=crates.io%20downloads" alt="crates.io downloads"></a>
<a href="https://www.npmjs.com/package/rust-anything"><img src="https://img.shields.io/npm/d18m/rust-anything?style=flat&colorA=111111&colorB=b34a1a&label=npm%20downloads" alt="npm downloads"></a>
</p>

**13.8K GitHub stars · 1.1K forks · 86 contributors** (read 2026-12-04) · #1 Rust repository of the day and the week on Trendshift · live on [Product Hunt](https://www.producthunt.com/products/rust-anything?launch=rust-anything) today

> Rust Anything has no translator inside. Your coding agent writes the Rust. Rust Anything records what the original code does, replays every recorded case against the port, and only calls the port done when every case matches. [Docs](https://rustanything.ai/)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/how-it-works-dark.svg">
    <img src="docs/assets/how-it-works-light.svg" width="880" alt="analyze plans what to port; rust-anything go bridges, records, lets your agent port and gates the result">
  </picture>
</p>

**Contents:** [Why](#why) · [Install](#install) · [Try it](#try-it) · [Results](#results) · [How it works](#how-it-works) · [Languages](#languages) · [Commands](#commands) · [Security and privacy](#security-and-privacy) · [Consulting](#consulting) · [Sponsors](#sponsors) · [License](#license) · [Community](#community)

## Why

Coding agents made rewriting cheap. The hard part is the question after: is the Rust version the same? Same output, same errors, same edge cases.

- **Done means same behavior, not "it compiles".** `gate` passes only when every recorded case matches, and `cargo fmt`, `clippy`, `cargo test`, an `unsafe` check and a stub check pass.
- **One function at a time.** Callers keep the same API, the rest of the app stays where it is, and `disable` switches back.
- **Whole apps too.** A Rust front door sits in front of a CLI or server and sends each request to Rust or to the original, so the app works at every step.
- **Runs on your machine.** No telemetry and no account. The plan (`analyze`) needs no model and costs no tokens.
- **Checked on real code.** Prettier: 17,224 of 17,224 recorded runs byte-identical. ESLint: 10,585 of 10,585. ffmpeg's libavutil: 226,447 of 226,447 recorded calls. See [Results](#results).

<p align="center">
<a href="https://trendshift.io/repositories/363468" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/363468/daily?language=Rust" alt="erkamyaman/rust-anything: #1 Rust repository of the day on Trendshift" width="250" height="55"/></a>
<a href="https://trendshift.io/repositories/363468" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/363468/weekly?language=Rust" alt="erkamyaman/rust-anything: #1 Rust repository of the week on Trendshift" width="250" height="55"/></a>
</p>

## Install


Paste this into your coding agent:

```text
Install Rust Anything with npm i -g rust-anything, then run rust-anything setup. Run rust-anything go -- <slow command of this app> and finish the port until rust-anything gate passes.
```

Or install it yourself:

```sh
cargo install rust-anything   # or: npm install -g rust-anything
rust-anything setup           # adds it to Claude Code, Codex, Cursor, Gemini CLI and OpenCode
rust-anyth