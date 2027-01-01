<p align="center">
  <img src="https://stencil.so/og/tern.jpg" alt="Tern: a neoterminal for the Electron-weary. A Tern window shows omp drawing a Mermaid diagram, a diff, typeset math and a web page.">
</p>

<p align="center">
  <strong>A Rust native workspace that will go anywhere you do.</strong>
  <strong><a href="https://stencil.so/tern">stencil.so/tern</a></strong>
</p>

<p align="center">
  <a href="https://build.stencil.so/tern"><img src="https://img.shields.io/badge/download-build.stencil.so-34E4C9?style=flat&colorA=222222" alt="Download"></a>
  <a href="https://docs.stencil.so/tern/"><img src="https://img.shields.io/badge/docs-docs.stencil.so-8F9BFF?style=flat&colorA=222222" alt="Docs"></a>
  <a href="app/tern/CHANGELOG.md"><img src="https://img.shields.io/badge/changelog-keep-E05735?style=flat&colorA=222222" alt="Changelog"></a>
  <a href="https://github.com/stencil-hq/tern/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/stencil-hq/tern/ci.yml?branch=main&style=flat&colorA=222222" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/stencil-hq/tern?style=flat&colorA=222222&colorB=58A6FF" alt="License"></a>
  <a href="https://www.rust-lang.org"><img src="https://img.shields.io/badge/Rust-DEA584?style=flat&colorA=222222&logo=rust&logoColor=white" alt="Rust"></a>
  <a href="https://discord.gg/xKRYqhyHZ4"><img src="https://img.shields.io/badge/Discord-5865F2?style=flat&colorA=222222&logo=discord&logoColor=white" alt="Discord"></a>
</p>

<p align="center">
  Built by <a href="https://stencil.so">Stencil Labs</a>, the team behind <a href="https://omp.sh">omp</a>
</p>

A neoterminal for the Electron-weary. Tern is a multiplexing terminal on Stencil's own native UI stack — a retained DOM, a CSS engine, text shaping and a GPU renderer, all in Rust — with no web view or bundled Chromium behind the interface. Sessions outlive the window, follow you to every screen, and keep the apps you ⌘-Tab to beside your shell.

**7** platforms · **13** built-in blocks · **73** command lenses · **5** GPU backends · **4** SDKs · **43** languages.

## Install

**macOS · Linux**

```sh
curl -fsSL https://stencil.so/tern.sh | sh
```

**Windows** (PowerShell)

```powershell
irm https://stencil.so/tern.ps1 | iex
```

The installers ([`install.sh`](install.sh), [`install.ps1`](install.ps1)) check each download against the release's signed manifest, and Tern then keeps itself up to date. Installers and archives for every platform, phones included, are on [build.stencil.so/tern](https://build.stencil.so/tern); [Getting Started](https://docs.stencil.so/tern/guide/getting-started.html) covers installing and the first launch.

With Nix, on Linux and Apple silicon macOS, `nix profile install github:stencil-hq/tern/v<version>` compiles a release on your machine; [Getting Started](https://docs.stencil.so/tern/guide/getting-started.html#nix) has the flake input.

Tern's official desktop sources are [stencil.so/tern](https://stencil.so/tern), [build.stencil.so/tern](https://build.stencil.so/tern) and [github.com/stencil-hq/tern](https://github.com/stencil-hq/tern). The app at tern.build is an unrelated project that also installs a `Tern.app` and a `tern` command. Stencil's macOS builds are signed with an Apple Developer ID and notarized, so you never need **Open Anyway** to run them; if macOS warns about malware, [check your copy](https://docs.stencil.so/tern/guide/getting-started.html#check-your-copy).

| Platform | Builds |
| --- | --- |
| macOS | Apple silicon and Intel |
| Windows | x86-64 and ARM64 |
| Linux | x86-64 and ARM64; Wayland and X11 |
| iPhone, iPad, Android | Apps that drive your computer's sessions |
| Browser | WebAssembly and WebGPU, served by `tern web serve` |

## Your shell, with the _workspace wired in_.

### 01 · Quit it. Reboot it. _You never lose work._

Panes run in a per-user session daemon, not in the window. Close the window, quit Tern or reboot, and every pane comes back in its directory over its saved screen and scrollback, with omp picking up mid-conversation. On macOS and Linux the daemon upgrades in place without ending a shell. `tern remote serve` does the same for a server, over QUIC.

### 02 · Desktop, phone, browser tab. _One session, exactly the same._

macOS, Windows and Linux windows, the iPhone, iPad and Android apps and a browser tab attach to the same session: type on one, the others follow. `tern remote setup user@host` installs Tern on a server over your own ssh, never with `sudo`. Connections run over QUIC, through Stencil's relay until a direct path answers, and hosts prove themselves with post-quantum keys.

### 03 · Diagrams, math, web pages. _Faster than a TUI draws text._

Mermaid, TeX math, diffs and live pages, without the web stack's baggage: programs describe their UI over the Tern Surface Protocol, locally or over ssh, and Tern lays it out, themes it and draws it natively. Outside Tern the same program prints p