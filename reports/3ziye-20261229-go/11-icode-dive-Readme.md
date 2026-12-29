<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="assets/branding/orb-banner.png" alt="iCode Dive — Say it. Dive does it. Voice-first computer-use harness and the Orb for coding agents." width="100%" />
</p>

<h1 align="center">Say it. Dive does it.</h1>

<p align="center">
  <strong>Voice control for your desktop and your coding agents — with approvals, an audit journal, and replay.</strong><br/>
  iCode Dive is an open-source alternative to OpenAI Skydive: a voice-first computer-use harness that transcribes your voice, asks a turn-based planning model what to do, checks every action against your policy, speaks the result, and hands confirmed prompts plus visuals to Claude Code, Codex, Gemini CLI, Cursor, and other coding agents.
</p>

<p align="center">
  <a href="https://github.com/icodehq/icode-dive/releases/latest/download/iCode-Dive-win-x64-setup.exe"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-Windows%20x64-0078D4?style=for-the-badge&logo=windows&logoColor=white"></a>
  <a href="https://github.com/icodehq/icode-dive/releases/latest/download/iCode-Dive-mac-arm64.dmg"><img alt="Download for macOS" src="https://img.shields.io/badge/Download-macOS%20arm64-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://github.com/icodehq/icode-dive/releases/latest/download/iCode-Dive-linux-x64.AppImage"><img alt="Download for Linux" src="https://img.shields.io/badge/Download-Linux%20x64-FCC624?style=for-the-badge&logo=linux&logoColor=black"></a>
  <a href="#quick-start"><img alt="Quick start" src="https://img.shields.io/badge/Quick%20start-3%20minutes-08C?style=for-the-badge"></a>
</p>

<p align="center">
  <sub>Direct downloads: Windows x64 (NSIS), macOS arm64 (DMG; <a href="https://github.com/icodehq/icode-dive/releases/latest/download/iCode-Dive-mac-x64.dmg">Intel x64</a>), Linux x64 (AppImage). Unsigned builds warn on first launch — see <a href="#install">Install</a>; if a direct link fails, use <a href="https://github.com/icodehq/icode-dive/releases/latest">GitHub Releases</a>.</sub>
</p>

<p align="center">
  <a href="https://github.com/icodehq/icode-dive/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/icodehq/icode-dive?style=flat&color=08C"></a>
  <a href="LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-08C?style=flat"></a>
  <img alt="Platforms: Windows, macOS, Linux" src="https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-08C?style=flat">
  <img alt="Telemetry: none" src="https://img.shields.io/badge/telemetry-none-08C?style=flat">
  <img alt="Version: v0.5.19" src="https://img.shields.io/badge/version-v0.5.19-08C?style=flat">
</p>

## Also from iCode: iCode Workbench

<p align="center">
  <a href="https://github.com/icodehq/icode-workbench">
    <img src="assets/branding/icode-workbench.svg" alt="" width="28" valign="middle" />
    <strong>iCode Workbench</strong> — Run a fleet of agents. Keep the judgment.
  </a><br/>
  <sub>The open-source, cross-platform agent development environment for Claude Code, Codex, OpenCode and Pi.<br/>
  Real terminals, Git worktrees, in-place review, local/WSL/remote hosts and a preview mobile companion.</sub><br/>
  <a href="https://github.com/icodehq/icode-workbench/releases/latest"><strong>Download Workbench</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/icodehq/icode-workbench#quick-start">Quick start</a> &nbsp;·&nbsp;
  <a href="https://github.com/icodehq/icode-workbench">GitHub</a>
</p>

Dive is the voice-first front door: speak to your screen, get a grounded prompt with
captured visuals, approve by voice, and hand off to your coding agent. Workbench is
the control room where that fleet runs and where you keep the final review.

## Quick start

1. **Download and install** the latest build for [Windows, macOS or Linux](https://github.com/icodehq/icode-dive/releases/latest). Unsigned builds show a first-launch warning; allow Screen Recording and Accessibility permissions when asked.
2. **Connect a provider.** On first launch, Onboarding asks you to choose one of the two voice modes and connect its model. **Agent mode** (default) uses a single provider preset that covers the turn-based planner, speech-to-text and text-to-speech: **MiniMax** (default: `MiniMax-M4` planner, `asr-1.0` STT, MiniMax TTS; China base `https://api.minimaxi.com/v1`, global `https://api.minimax.io/v1`), **DeepSeek** (experimental: `deepseek-flash` planner, DeepSeek ASR/TTS, base `https://api.deepseek.com`), **Qwen** (experimental quality-first: `qwen3.8-max` planner, `qwen-audio-3.1-asr-flash` STT, `qwen-audio-3.1-tts-plus` TTS; one Alibaba Cloud Bailian API key + Workspace ID + region), or **Claude** (experimental adapter-only planner, not live-verified; Claude has no STT/TTS, so pair it with MiniMax, Qwen Audio or DeepSeek voice). Each preset has its own API key; C