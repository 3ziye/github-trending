<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/tela-banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/tela-banner-light.png">
    <img alt="sfumato tela: bare-metal C++20 and CUDA inference engine for MiniMax-H3 and Ideogram 4.6" src="docs/assets/tela-banner-dark.png" width="100%">
  </picture>
</p>

<h3 align="center">
Bare-metal C++20 and CUDA inference for MiniMax-H3 video &amp; audio, Ideogram 4.6 image editing, and 2D/3D upscaling
</h3>

<p align="center">
| <a href="#about"><b>Why tela</b></a> | <a href="#benchmarks"><b>Benchmarks</b></a> | <a href="#spectral-tracing---spectral"><b>Spectral Tracing</b></a> | <a href="#ideogram-46-dev-t2i--multi-ref-image-editing"><b>Ideogram 4.6</b></a> | <a href="#native-2d3d-upscaling---upscaler--relayvsr--seedvr2"><b>Upscalers</b></a> | <a href="#plato-keys---plato-key--small-qwen3-vl-2b--4b--8b-encoders"><b>Plato Keys</b></a> | <a href="#controlnet---controlnet--control"><b>ControlNet</b></a> | <a href="#visual-showcase"><b>Showcase</b></a> | <a href="#getting-started"><b>Quickstart</b></a> | <a href="docs/cli.md"><b>CLI &amp; Server Docs</b></a> | <a href="https://huggingface.co/sfumato-ai/MiniMax-H3-INT4"><b>INT4 Weights</b></a> | <a href="https://huggingface.co/sfumato-ai/MiniMax-H3-NVFP4"><b>NVFP4 Weights</b></a> | <a href="skills/tela/SKILL.md"><b>Agent Skill</b></a> | <a href="#license"><b>Enterprise &amp; License</b></a> |
</p>

> **Supported GPUs:** **NVIDIA RTX 20 / 30 / 40 / 50 series** (`sm_75` Turing / Tesla T4, `sm_86` Ampere, `sm_89` Ada Lovelace, `sm_120` / `sm_121` Blackwell, RTX PRO 6000, and DGX Spark). Release installers ship `sm_86`/`sm_89`/`sm_120` fatbins — build from source with `-DCMAKE_CUDA_ARCHITECTURES=75` (or `native`) for Turing / T4. `sm_80` (A100) is not supported.

*We are shipping like crazy, we will introduce bugs, regression and fix them on the clock - we are in beta, till we hit v1.0.0 do not consider it stable but workable - love you guys 💝*

### Quick Install

```bash
# Linux (x86_64)
curl -fsSL https://raw.githubusercontent.com/sfumato-ai/tela/main/install.sh | sh
```

```powershell
# Windows (x86_64, PowerShell)
irm https://raw.githubusercontent.com/sfumato-ai/tela/main/install.ps1 | iex
```

Installs the portable `sm_86`/`sm_89`/`sm_120` release fatbin and runs `tela doctor`. Override with `TELA_VERSION` or `TELA_INSTALL_DIR`. See [Getting Started](#getting-started) for manual archives and ARM64 / DGX Spark source builds.

> [!IMPORTANT]
> **Commercial & Enterprise Licensing (`BUSL-1.1`):** Free for personal, academic, evaluation, and commercial use under **$1M** in revenue/funding. Using `tela` in production at **>= $1M**, offering a **hosted inference API**, or need **custom CUDA / Blackwell kernels**?
> **[Book a 15-min licensing call](https://calendly.com/lorenzo-padoan-scrapegraphai/sfumato-ai-license)** · **[enterprise@scrapegraphai.com](mailto:enterprise@scrapegraphai.com)** · [Enterprise Licensing](ENTERPRISE.md) · [BUSL-1.1](LICENSE)

---

## About

**Agents do not connect nodes with wires. They run code.**

Most open-source video and image generation still lives inside Python node graphs built for dragging wires by hand. `tela` is a zero-Python, single-binary C++20 and CUDA engine for [MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3) (`Ref2VA`, `FL2VA`, [MiniMax-H3-Image](https://huggingface.co/Comfy-Org/MiniMax-H3-Image), [FastH3 Omni](https://huggingface.co/FastVideo/FastH3-Omni-Comfy), [pi-H3](https://arxiv.org/abs/2611.22287), [Viggle Remake](https://huggingface.co/Viggle/Viggle-Remake)), [Ideogram 4.6 dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) (text-to-image, typography, and multi-reference image editing), and native 2D/3D upscaling (`RelayVSR`, `SeedVR2`). It ships with predictable CLI flags, an OpenAI-compatible HTTP server, thin ComfyUI nodes, and a task-based [agent skill](skills/tela/SKILL.md).

| Live RTX 4090 CLI HUD · Still | Live RTX 4090 CLI HUD · Video |
|:---:|:---:|
| <img src="docs/assets/cli-hud-live.gif" width="400" alt="RTX 4090 still Kitty HUD"> | <img src="docs/assets/cli-hud-crush-video.gif" width="400" alt="RTX 4090 video mini-GIF Kitty HUD"> |
| 25-step Euler · 6.7 s DiT · 0.8 s decode · inline Kitty preview | 94-frame live mini-GIF across steps 1/6 to 6/6 · 1.4 s decode |

<p align="center">
  <img src="docs/assets/fig_speedup_vs_comfyui.png" alt="ComfyUI 0.45 vs tela Speed and Peak VRAM Across Modalities on RTX 4090" width="100%">
</p>

What ships in the binary:

- **Faster than ComfyUI 0.45 across every modality:** 2.7×–4.0× faster cold boot and 1.38×–1.60× faster dense **INT8** inference on RTX 4090 with default `--quant dit=int8 --quant text=int8`. Built-in speedups include [Spark](https://arxiv.org/abs/2611.24256) sparse attention, [TeaCache](https://arxiv.org/abs/2411.19108), model-agnostic **LiteCa** step caching (`--step-cache liteca`, **`1.70×–1.88×` DiT** at 