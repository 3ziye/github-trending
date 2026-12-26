<p align="center">
  <a href="https://saadkamal.github.io/opensky/"><img src="docs/social.png" width="600" alt="Opensky — Your computer, by voice. Open source. Use your ChatGPT plan, your own key or local AI."></a>
</p>

# The best open-source alternative to OpenAI Skydive

**Opensky is a free AI desktop agent for macOS, Windows and Linux.** Tell it what to do by voice or text. It can open apps, point to buttons, click, scroll and type across windows. Sign in with ChatGPT, use your own API key, or [keep everything on your computer](docs/local.md). Voice works as soon as you install it on Mac and Windows.

**[Download Opensky](#download)** · [33-second demo](https://saadkamal.github.io/opensky/#demo) · [Quick start](#quick-start) · [Compare with Skydive](#opensky-vs-openai-skydive) · [FAQ](#frequently-asked-questions) · [74 languages](docs/languages/README.md)

**📣 [Thank you, and where I want to take Opensky](ANNOUNCEMENT.md).** A note from Saad to everyone who’s using Opensky or helping to build it.

[Community discussions](https://github.com/saadkamal/opensky/discussions) · [Roadmap and where to help](ROADMAP.md) · [Product guide](PRODUCT.md) · [Every screen](design/SCREENS.md) · [Contributing](CONTRIBUTING.md) · [Security and privacy](SECURITY.md) · [How decisions are made](GOVERNANCE.md)

<p align="center">
  <a href="https://saadkamal.github.io/opensky/#demo"><img src="docs/demo/opensky.gif" width="640" alt="Asked to pull up reviews for a pink camera, Opensky opens the review and spots that it covers the white version."></a>
</p>

**“Can you pull up the reviews?”** I was shopping for a pink camera. Opensky found the only review and pointed out that it was for the white version. [How I recorded it](#shopping-by-voice).

<p align="center">
  <a href="https://github.com/saadkamal/opensky/actions/workflows/ci.yml"><img alt="Build and test" src="https://github.com/saadkamal/opensky/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://github.com/saadkamal/opensky/releases"><img alt="GitHub release" src="https://img.shields.io/github/v/release/saadkamal/opensky?color=2768ed&amp;label=download"></a>
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-1767d6"></a>
  <a href="docs/linux.md"><img alt="Omarchy setup" src="https://img.shields.io/badge/Omarchy-Hyprland-165d74"></a>
</p>

## Download

[Opensky 0.9.17](https://github.com/saadkamal/opensky/releases/tag/v0.9.17) · [SHA-256 checksums](https://github.com/saadkamal/opensky/releases/download/v0.9.17/SHA256SUMS) · [Build from source](#build-from-source)

| Desktop               | Download                                                                                                                                                                                                                       | First launch                                                                                                             |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| macOS · Apple Silicon | [**Mac installer (.dmg)**](https://github.com/saadkamal/opensky/releases/download/v0.9.17/Opensky-0.9.17-mac-arm64.dmg) · [ZIP](https://github.com/saadkamal/opensky/releases/download/v0.9.17/Opensky-0.9.17-mac-arm64.zip)       | Open the DMG and drag Opensky to Applications.                                                                           |
| Windows · x64         | [**Windows installer (.exe)**](https://github.com/saadkamal/opensky/releases/download/v0.9.17/Opensky-0.9.17-win-x64-Setup.exe) · [ZIP](https://github.com/saadkamal/opensky/releases/download/v0.9.17/Opensky-0.9.17-win-x64.zip) | Run Setup. For the ZIP, extract the whole folder and open `Opensky.exe`.                                                 |
| Linux · x64           | [**AppImage**](https://github.com/saadkamal/opensky/releases/download/v0.9.17/Opensky-0.9.17-linux-x64.AppImage) · [tar.gz](https://github.com/saadkamal/opensky/releases/download/v0.9.17/Opensky-0.9.17-linux-x64.tar.gz)        | Install the [desktop tools](docs/linux.md) and make the AppImage executable. For tar.gz, extract it and run `./opensky`. |

**The Mac and Windows downloads are signed.** Apple also notarized the Mac app and disk image.

**A Windows PC with an ARM processor?** Use the same Windows download. It includes ARM programs for speech and the private AI, and Opensky picks them by itself.

**Updating from 0.8.0 or earlier?** Your AI, keys and settings stay. The app looks different and setup is new, so you may want to run **Settings → More → Set up again**. Leave Smart App Control enabled on Windows.

**Try it without an account or API key.** When setu