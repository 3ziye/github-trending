<p align="center"><img src="assets/logo-horizontal.svg" width="360" alt="Linger"></p>

<p align="center"><b>Linger is an open-source personal agent with a Claude-class brain running locally on your PC.</b></p>

<p align="center">
  <b>Open-Source</b>&nbsp;&nbsp;·&nbsp;&nbsp;<b>Local AI</b>&nbsp;&nbsp;·&nbsp;&nbsp;<b>Consumer Macs &amp; PCs</b>
</p>

<p align="center">
  <a href="https://docs.heylinger.com/"><img height="28" alt="Documentation" src="https://img.shields.io/badge/Docs-0975ce?style=for-the-badge"></a>
  <a href="https://github.com/simplexai-labs/PolyStrata"><img height="28" alt="Powered by PolyStrata" src="https://img.shields.io/badge/Powered%20by-PolyStrata-1a1a16?logo=github&logoColor=white&amp;style=for-the-badge"></a>
  <a href="https://github.com/Niko1221/Strata"><img height="28" alt="Powered by Strata" src="https://img.shields.io/badge/Powered%20by-Strata-1a1a16?logo=github&logoColor=white&amp;style=for-the-badge"></a>
</p>

<p align="center">
  <a href="https://discord.gg/bmgnw6pdZ7"><img height="28" alt="Join our Discord" src="https://img.shields.io/badge/Discord-5865F2?logo=discord&amp;logoColor=white&amp;style=for-the-badge"></a>
  <a href="https://x.com/HeyLingerAI"><img height="28" alt="Follow on X" src="https://img.shields.io/badge/@HeyLingerAI-000000?logo=x&logoColor=white&amp;style=for-the-badge"></a>
  <a href="https://www.youtube.com/@HeyLingerAI"><img height="28" alt="YouTube" src="https://img.shields.io/badge/YouTube-FF0000?logo=youtube&logoColor=white&amp;style=for-the-badge"></a>
  <a href="https://www.reddit.com/user/HeyLinger/"><img height="28" alt="Reddit" src="https://img.shields.io/badge/Reddit-FF4500?logo=reddit&logoColor=white&amp;style=for-the-badge"></a>
</p>

<p align="center"><a href="assets/linger-story.mp4"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/linger-story-poster.jpg"><img src="assets/linger-story.webp" width="900" alt="Linger in 28.5 seconds: a metal laptop opens, sets up a local model and connects apps. Mail, chats and meetings become shared memory. One request assembles an agent team; an agent uses the browser and waits for approval before sending an email. A timely reminder leads to a calendar booking, then the laptop closes."></picture></a></p>

- **A Claude-class brain, running locally.** A 125B model on a 12 GB GPU, on everyday Macs and PCs.
- **The Grok Bot experience on your PC.** Zero token fees for local inference.
- **A loyal AI sidekick.** It remembers what matters, proactively gets things done, and keeps your data on your device.

## 📣 Latest news

- 🚀 **2026-12:** Added [PolyStrata v0.2.20-poly.10](https://github.com/simplexai-labs/PolyStrata/releases/tag/v0.2.20-poly.10) with **Qwen4-35B-A3B** (native vision, embedded MTP, true zero-thinking `none` reasoning effort) and **BasinKV** sparse long-context KV offload across Windows/Linux CUDA and Apple Silicon Metal — **82–94 tok/s** at **128K** (`UD-Q3_K_XL`, 8 GB NVIDIA VRAM cap), **131–191 tok/s** up to **256K** on an RTX 4090 D 24 GB (`UD-Q4_K_XL`), and **105 tok/s** at **256K** on Apple M5 Ultra Metal (`UD-Q4_K_XL`). Install it from **Settings › Models** in Linger Desktop `0.2.1`. ⚡
- 🚀 **2026-11:** Added [PolyStrata v0.2.20-poly.6](https://github.com/simplexai-labs/PolyStrata/releases/tag/v0.2.20-poly.6) with **Inkling 2 Mini** support — up to **53 tok/s** on an 8 GB laptop GPU, **68 tok/s** on a 12 GB RTX 3060, and **196 tok/s** on an RTX 5090. ⚡

## Cool features

### Local models: A Claude-class brain on a 12 GB GPU

<a href="docs/local-inference.md"><img src="assets/feature-local-moe.webp" width="100%" alt="Local models: run a 125B model on a 12 GB GPU, powered by PolyStrata. Two panels compare the same model, Qwen3.8-Flash-Next (125B), whose 2-bit file is 39 GB. GPU only, the baseline: the whole model has to fit on the card; it slides onto a 12 GB GPU, only 12 GB fits and the other 27 GB has nowhere to go, so it needs 39 GB or more of VRAM, more than an RTX 5090. With PolyStrata: for each token a router picks a few experts and sends it down a wire to where they sit. The experts used most stay on the 12 GB GPU, those used sometimes wait in 64 GB of RAM and those used rarely on the SSD. An expert in RAM that keeps being picked moves up to the GPU, and one picked on the SSD is read into RAM. Result: 45.5 tokens per second on a 12 GB RTX 3060"></a>

Efficient AI model–harness co-design brings a full local agent to consumer Macs and PCs. Our MoE inference engine, PolyStrata, keeps a model's busiest experts on your GPU and the rest in RAM or on SSD, so larger models run with less GPU memory: the **125B** Qwen3.8-Flash-Next runs on a **12 GB card** with 64 GB of RAM. The model runs on your own machine instead of a remote server, so there is no cloud bill and no token fee. With **BasinKV** sparse KV offload in PolyStrata `v0.2.20-poly.10`, long conversations up to **128K–256K** also stay within consumer VRAM limits instead of running out of memory — including **