<p align="center">
  <a href="https://opencode.ai">
    <picture>
      <source srcset="https://opencode.ai/brand/files/opencode-wordmark-transparent-dark.svg" media="(prefers-color-scheme: dark)">
      <source srcset="https://opencode.ai/brand/files/opencode-wordmark-transparent-light.svg" media="(prefers-color-scheme: light)">
      <img src="https://opencode.ai/brand/files/opencode-wordmark-transparent-light.svg" alt="OpenCode" height="44">
    </picture>
  </a>
</p>

<h3 align="center">OpenCode (Rune)</h3>

<p align="center">
  OpenCode Desktop, rewritten from scratch in Rust on <a href="https://github.com/anomalyco/rune">Rune</a>.<br>
  10–100× faster and lighter. Native on macOS, Windows, and Linux — and the same app in the browser over WebGPU.
</p>

<p align="center">
  <a href="https://opencode.ai"><picture><source srcset="https://opencode.ai/brand/badges/opencode-built-with-a-dark-20.svg" media="(prefers-color-scheme: dark)"><source srcset="https://opencode.ai/brand/badges/opencode-built-with-a-light-20.svg" media="(prefers-color-scheme: light)"><img src="https://opencode.ai/brand/badges/opencode-built-with-a-light-20.svg" alt="Built with OpenCode" height="20"></picture></a>
  <img src="https://img.shields.io/badge/engine-Rune-242424?style=flat-square&labelColor=161616" alt="Engine: Rune" height="20">
  <img src="https://img.shields.io/badge/backends-Metal%20%C2%B7%20DX12%20%C2%B7%20Vulkan%20%C2%B7%20WebGPU-242424?style=flat-square&labelColor=161616" alt="Backends: Metal, DX12, Vulkan, WebGPU" height="20">
</p>

<p align="center">
  <picture>
    <source srcset="docs/assets/app-hero-dark.png" media="(prefers-color-scheme: dark)">
    <source srcset="docs/assets/app-hero-light.png" media="(prefers-color-scheme: light)">
    <img src="docs/assets/app-hero-light.png" alt="OpenCode (Rune) session with native GPU generative UI, vector flowchart, and split diff review" width="100%">
  </picture>
</p>

## Try the `dev` build

No Electron, no DOM, no Chromium at startup. Download the latest `dev` build:

| Platform | Download (`dev`) |
| --- | --- |
| **macOS** | [Apple Silicon (`.dmg`)](https://anoma.ly/release/opencode/desktop-rune/dev/macos-arm64-dmg) · [Intel (`.dmg`)](https://anoma.ly/release/opencode/desktop-rune/dev/macos-x64-dmg) |
| **Windows** | [x64 setup](https://anoma.ly/release/opencode/desktop-rune/dev/windows-x64-setup) · [arm64 setup](https://anoma.ly/release/opencode/desktop-rune/dev/windows-arm64-setup) |
| **Linux x64** | [AppImage](https://anoma.ly/release/opencode/desktop-rune/dev/linux-x64-appimage) · [DEB](https://anoma.ly/release/opencode/desktop-rune/dev/linux-x64-deb) · [RPM](https://anoma.ly/release/opencode/desktop-rune/dev/linux-x64-rpm) |
| **Linux arm64** | [AppImage](https://anoma.ly/release/opencode/desktop-rune/dev/linux-arm64-appimage) · [DEB](https://anoma.ly/release/opencode/desktop-rune/dev/linux-arm64-deb) · [RPM](https://anoma.ly/release/opencode/desktop-rune/dev/linux-arm64-rpm) |

<sub>Set <code>chmod +x</code> on Linux AppImage files. macOS and Windows <code>dev</code> builds auto-update in the background. Want to test a pull request alongside <code>dev</code>? See <a href="docs/trying-opencode-rune.md">docs/trying-opencode-rune.md</a>. Release channels and signing: <a href="docs/releasing.md">docs/releasing.md</a>.</sub>

## What's inside

<p align="center">
  <img src="docs/assets/showcase-terminal.png" alt="Side tabs, session timeline, and Ghostty-VT terminal pane" width="49%">
  <img src="docs/assets/showcase-diagram.png" alt="Native GPU vector sequence diagram in light mode" width="49%">
</p>
<p align="center">
  <img src="docs/assets/showcase-appearance.png" alt="Settings Appearance showing Windfoil GPU outline text rendering" width="49%">
  <img src="docs/assets/showcase-egg.png" alt="New-session wordmark Easter egg: 800-pin 3D GPU board and lodger" width="49%">
</p>

- **Windfoil GPU text.** Draws each glyph's exact coverage directly from its vector outline on the GPU, so text stays sharp while zooming or moving.
- **Zero Chromium at startup.** The built-in browser pane (`⌃⌘B` / `Ctrl+Alt+B`) fetches an isolated CEF sidecar (`apps/browser-engine`) lazily on demand. If you never open it, you never pay for it.
- **Real native engines.** **Ghostty-VT** (`libghostty-vt`) terminal tabs, virtualized syntax-highlighted code and split diffs (`opencode-code-view`), native GPU ```` ```ui ```` generative UI and vector diagrams (`rune-parts`), lazy-downloaded Word/Excel/PowerPoint previews (`apps/office-engine` + `office-protocol`), local **Hex** voice dictation (`hex-client`), crash-safe SQLite with an mmap draft journal (`opencode-storage`), and 63 locales with RTL.
- **0 ms UI iteration.** Built-in Psychoscript JS plugins (`plugins/*`) reload live in place with `--plugin-hot` without touching `rustc`.
- **Headless eyes, zero tests.** By policy, this repo has no automated tests or mocks (*"Application code is truth"*, see [AGENTS.md](AGENTS.md)). The binary render