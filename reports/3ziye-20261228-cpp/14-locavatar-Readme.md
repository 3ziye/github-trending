<div align="center">

# LocAvatar

**Local video generation · S3 and H3 voice avatars, WearAct virtual try-on and Loxi-Edit character swap**

[![Product](https://img.shields.io/badge/Website-locraft.app%2Flocavatar-087db7.svg)](https://locraft.app/locavatar/)
[![Release](https://img.shields.io/badge/Release-Win%20NV%20v1.0.1%20(cu128)%20%C2%B7%20AMD%2FMac%20v1.0.0-e11d48.svg)](https://github.com/locraftapp/locavatar/releases/tag/v1.0.1)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%26%20Windows%20(CUDA%20%2F%20ROCm)%20%26%20macOS%20(MLX)-blue.svg)](#desktop-app)
[![Windows](https://img.shields.io/badge/Windows-NVIDIA%20v1.0.1%20(cu128)%20%26%20AMD%20v1.0.0-0078d4.svg)](#desktop-app)
[![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon%20v1.0.0-blue.svg)](#macos-apple-silicon-desktop-app-v100--zero-homebrew-swift-mlx-dmg)
[![Vidu S3](https://img.shields.io/badge/HF-vidu--s3--avatar--mini--int4-yellow.svg)](https://huggingface.co/locraftapp/vidu-s3-avatar-mini-int4)
[![H3 Realtime](https://img.shields.io/badge/HF-h3--realtime-purple.svg)](https://huggingface.co/locraftapp/h3-realtime)
[![WearAct-480p](https://img.shields.io/badge/HF-wearact--480p--fp8-10b981.svg)](https://huggingface.co/locraftapp/wearact-480p-fp8)
[![Loxi-Edit](https://img.shields.io/badge/HF-loxi--edit--fp8-2563eb.svg)](https://huggingface.co/locraftapp/loxi-edit-fp8)
[![License](https://img.shields.io/badge/License-BUSL--1.1%20(Engine)-green.svg)](#license)

**English** | [简体中文](README.zh-CN.md)

</div>

<p align="center">
  <a href="docs/videos/overview-en.mp4"><img src="docs/images/overview-en.gif" width="720" alt="S3 · H3 · WearAct · Loxi-Edit" /></a>
  <br />
  <a href="docs/videos/overview-en.mp4"><strong>▶ Watch the four demo interfaces side by side · 22 s</strong></a>
</p>

---

## Why LocAvatar?

**LocAvatar** brings the entire real-time voice-to-video interactive avatar stack onto a **single local NVIDIA GPU** — with native C++20/CUDA engines for both **Vidu S3** and **SenseNova-Realita V1.0 (MiniMax-H3)**:

- **100% Local & Privacy-Preserving**: Silero VAD, SenseVoice-Small-INT8 (ASR), MOSS-TTS-Nano-100M (TTS + zero-shot voice cloning), video generation (**Vidu S3** or **SenseNova-Realita H3**), and 2×/4× **NanoVSR** super-resolution all run locally.
- **Above Real-Time Generation**: Up to **40.66 fps** (`384×2 → 768×1280`) and **29.7 fps** (`480×2 → 960×1280` streaming) with Vidu S3, and **29.0 fps** (`480×640` 1×) / **27.6 fps** (`384` Sol-24L VAE) with SenseNova-Realita H3 on a single RTX 5090; **24.57–26.68 fps** (`288×2` / `288` Vidu S3) and **21.5 fps** (`288` Sol-24L Realita H3) on a single RTX 4090.
- **Dual-Engine Flexibility**: Switch live between **Vidu S3** (ultra-sharp 2-stage Backbone+Refiner) and **SenseNova-Realita H3** (17-frame causal KV-cache streaming, RefA2V & RefA2VA, FAST8 / 24L Sol-H3 / Full 36L Video VAEs).
- **Custom Portraits & OpenAI-Compatible LLMs**: Upload any portrait ratio (`288×2` up to `768`), chat out of the box or connect any local/cloud OpenAI-compatible LLM.
- **Real-Time Virtual Try-On (`WearAct-480p`)**: Pure C++20/CUDA native engine (zero Python, zero LibTorch) running **35.4–36.5 fps** steady (`33.76 fps` e2e) at `480×832` in **10.69 GiB VRAM** on RTX 5090, and **24.53 fps** steady (`480×832`, **10.57 GiB**) / **40.25 fps** steady (`384×672`, **9.30 GiB**) on a single **RTX 4090 (`sm_89`)** — built directly into the LocAvatar Web Demo (`Live Try-On · WearAct`).

---

## Voice avatars

| Model | Showcase |
| --- | --- |
| Vidu S3 Avatar Mini | [▶ Voice Avatar UI showcase · 26 s](docs/videos/demo-en.mp4) |
| SenseNova-Realita H3 | [▶ Voice Avatar UI showcase · 6 cases](docs/videos/h3-avatar-showcase-en.mp4) · [Web dialogue · 36 s](https://huggingface.co/locraftapp/h3-realtime/resolve/main/demos/char01_realita_h3_en_480x2_ui.mp4) |

## Three-Engine Side-by-Side Comparison (RTX 5090 & RTX 4090)

Same anime portrait (`locavatar-char-01`, 3:4), identical 3-turn local MOSS-TTS 48 kHz voice dialogue, comparing **Vidu S3** vs **SenseNova-Realita H3 (Sol-24L VAE)** vs **Original H3 (Pi-H3 1.5 2-step DWD)** on RTX 5090:

<!-- GITHUB_INLINE_VIDEO: Drag char01_compare_3in1_en_480x2.mp4 into GitHub editor and paste the user-attachments URL here for native inline playback -->
<p align="center">
  <a href="https://huggingface.co/locraftapp/h3-realtime/resolve/main/demos/char01_compare_3in1_en_480x2.mp4">
    <img src="docs/images/char01-compare-en.jpg" alt="Play the 3-Engine Side-by-Side Comparison (EN, 480x2)" width="900" />
  </a>
</p>

<p align="center">
  <a href="https://huggingface.co/locraftapp/h3-realtime/resolve/main/demos/char01_compare_3in1_en_480x2.mp4"><strong>▶ Watch RTX 5090 3-Engine Comparison (480×2 → 960×1280, 1080p)</strong></a>
</p>

Same 3-engine comparison measured on a single **RTX 4090 (`sm_89`, 22.5 GiB)** at **`384×2` (`384×512` → `768×1024`)** and **`288×2` (`288×384` → `576×768`)**:

<!-- GITHUB_INLINE_VIDEO: Drag char01_compare_3in1_en_384x2_4090.mp4 in