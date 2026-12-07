<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/tela-banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/tela-banner-light.png">
    <img alt="sfumato tela: bare-metal C++20 and CUDA inference engine for MiniMax-H3" src="docs/assets/tela-banner-dark.png" width="100%">
  </picture>
</p>

<h3 align="center">
Bare-metal C++20 and CUDA inference for MiniMax-H3 video, audio, and 16 MP stills
</h3>

<p align="center">
| <a href="#about"><b>Why tela</b></a> | <a href="#benchmarks"><b>Benchmarks</b></a> | <a href="#visual-showcase"><b>Showcase</b></a> | <a href="#getting-started"><b>Quickstart</b></a> | <a href="docs/cli.md"><b>CLI &amp; Server Docs</b></a> | <a href="https://huggingface.co/sfumato-ai/MiniMax-H3-INT4"><b>INT4 Weights</b></a> | <a href="https://huggingface.co/sfumato-ai/MiniMax-H3-NVFP4"><b>NVFP4 Weights</b></a> | <a href="skills/tela/SKILL.md"><b>Agent Skill</b></a> |
</p>

> **Supported GPUs:** **NVIDIA RTX 30 / 40 / 50 series only** (`sm_86` Ampere, `sm_89` Ada Lovelace, `sm_120` / `sm_121` Blackwell, RTX PRO 6000, and DGX Spark). Older architectures (`sm_75` Turing / RTX 20xx, `sm_80` A100/H100) are not supported.

---

## About

**Agents do not connect nodes with wires. They run code.**

Most open-source video and image generation still lives inside Python node graphs designed for dragging wires by hand. `tela` is a zero-Python, single-binary C++20 and CUDA inference engine for the [MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3) model family (`Ref2VA`, `FL2VA`, [MiniMax-H3-Image](https://huggingface.co/Comfy-Org/MiniMax-H3-Image), [pi-H3](https://arxiv.org/abs/2611.22287), and [Viggle Remake](https://huggingface.co/Viggle/Viggle-Remake)) with predictable CLI flags, an OpenAI-compatible HTTP server, thin ComfyUI nodes, and an [agent skill](skills/tela/SKILL.md).

| Live RTX 4090 CLI HUD · Still | Live RTX 4090 CLI HUD · Video |
|:---:|:---:|
| <img src="docs/assets/cli-hud-live.gif" width="400" alt="RTX 4090 still Kitty HUD"> | <img src="docs/assets/cli-hud-crush-video.gif" width="400" alt="RTX 4090 video mini-GIF Kitty HUD"> |
| 25-step Euler, 6.7 s DiT, 0.8 s decode, inline Kitty preview | 94-frame live mini-GIF across steps 1/6 to 6/6, 1.4 s decode |

<p align="center">
  <img src="docs/assets/fig_speedup_vs_comfyui.png" alt="ComfyUI 0.45 vs tela Speed and Peak VRAM Across Modalities on RTX 4090" width="100%">
</p>

What ships in the binary:

- **Pre-calibrated 4-bit DiT & text weights:** Universal `11.8 GB` [`MiniMax-H3-INT4`](https://huggingface.co/sfumato-ai/MiniMax-H3-INT4) and [`Viggle-Remake-INT4`](https://huggingface.co/sfumato-ai/Viggle-Remake-INT4) DiTs calibrated with Full-Hessian [HSVDQuant](https://arxiv.org/abs/2610.11315) + Hadamard-[GPTQ](https://arxiv.org/abs/2210.17323), Blackwell `12.8 GB` [`MiniMax-H3-NVFP4`](https://huggingface.co/sfumato-ai/MiniMax-H3-NVFP4) and [`Viggle-Remake-NVFP4`](https://huggingface.co/sfumato-ai/Viggle-Remake-NVFP4) using [SmoothQuant](https://arxiv.org/abs/2211.10438) + [AWQ](https://arxiv.org/abs/2306.00978) + rank-32 [SVDQuant](https://arxiv.org/abs/2411.05007) + [Four Over Six](https://arxiv.org/abs/2512.02010), plus 4-bit [Qwen3-VL](https://huggingface.co/Qwen) 32B text encoders (`14.73 GB` universal W4A8 and `15.69 GB` direct [`Comfy-Org/MiniMax-H3`](https://huggingface.co/Comfy-Org/MiniMax-H3) NVFP4-AWQ on Blackwell).
- **Faster than ComfyUI 0.45 across every modality:** 2.4× to 3.2× faster cold boot and faster dense INT8 inference on RTX 4090, with built-in [Spark](https://arxiv.org/abs/2611.24256) sparse attention and [TeaCache](https://arxiv.org/abs/2411.19108).
- **Zero-spill CUDA/PTX kernels:** Native Blackwell `NVFP4` and `NVFP4A8` (`sm_120`/`sm_121`) GEMMs and [SageAttention3](https://arxiv.org/abs/2505.11594)-style micro-scaled NVFP4 attention, `W4A8` Tensor Core GEMMs, [SageAttention](https://arxiv.org/abs/2410.02367) FP8/INT8, [FlashAttention-2](https://arxiv.org/abs/2307.08691), and [SpargeAttn](https://arxiv.org/abs/2502.18137) PV-Skip.
- **6 GB to 96 GB VRAM scaling & creator controls:** Hugepage streaming down to 6 GB GPUs, flat-VRAM [MultiDiffusion](https://arxiv.org/abs/2302.08113) windowing up to 60 s+ with `--window-blend warmup`, localized video/image inpainting (`--canvas` + `--mask`), high-detail `--facefix`, reusable `--refmod` latents, multi-shot `--shots` storyboards, decoder-free [pi-H3 1.5](https://huggingface.co/Lakonik/pi-H3) DWD, and native 16.82 MP stills via [Ostris 2D Image VAE](https://huggingface.co/ostris/ostris_h3_image_vae).
- **Zero-symlink model lookup & agent-ready serving:** Single binary (`tela render`, `tela refmod`, `tela serve`, `tela doctor`, `tela quantize`) that reads `$TELA_MODELS` (`~/.tela/models`) and falls back automatically to `$COMFYUI_MODELS` (`~/ComfyUI/models`), exposes an OpenAI-compatible `/v1/*` server with warm Qwen3-VL KV prefix cache plus thin ComfyUI nodes ([`comfyui/`](comfyui/REA