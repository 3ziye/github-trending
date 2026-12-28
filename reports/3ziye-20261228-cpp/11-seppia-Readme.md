<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/seppia-banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/seppia-banner-light.png">
    <img alt="sfumato seppia: bare-metal C++20 and CUDA LLM inference engine" src="docs/assets/seppia-banner-dark.png" width="100%">
  </picture>
</p>

<h3 align="center">
One of the fastest LLM inference engines in the world — bare-metal C++20 &amp; CUDA, zero runtime dependencies.
</h3>

<p align="center">
| <a href="#supported-models"><b>Models</b></a> | <a href="#benchmarks"><b>Benchmarks</b></a> | <a href="#serve"><b>Serve</b></a> | <a href="#chat-ui"><b>Chat UI</b></a> | <a href="#kv-cache"><b>KV Cache</b></a> | <a href="#batching"><b>Batching</b></a> | <a href="#quickstart"><b>Quickstart</b></a> | <a href="#build"><b>Build</b></a> | <a href="docs/CLI.md"><b>CLI</b></a> | <a href="#license"><b>License</b></a> |
</p>

<p align="center">
  <b>Anthropic banned us for building this, so we use Gemini Neon.</b><br><br>
  <img alt="Anthropic account ban email" src="docs/assets/anthropic-ban.jpeg" width="300">
</p>

[🚨 WHY SEPPIA EXISTS 🚨](https://github.com/sfumato-ai/seppia/issues/509)

`seppia` is a single-binary C++20/CUDA LLM inference engine — no Python, no PyTorch, no external runtime stack, verified at `0` register spills and `0.00 MiB` VRAM leak. Sibling project: [sfumato-ai/tela](https://github.com/sfumato-ai/tela).

- **Supported GPUs:** NVIDIA RTX 30 / 40 / 50 series (`sm_86` Ampere, `sm_89` Ada Lovelace, `sm_120` / `sm_120a` Blackwell, RTX PRO 6000, and `sm_121` DGX Spark). Release installers ship `sm_86`/`sm_89`/`sm_120` fatbins — build from source with `--preset sm121` for DGX Spark (or `-DCMAKE_CUDA_ARCHITECTURES=80` for A100). `sm_75` (Turing / RTX 20 / T4) is not supported.

> We are shipping like crazy, we will introduce bugs, regression and fix them on the clock - we are in beta, till we hit v1.0.0 do not consider it stable but workable - love you guys 💝

> [!IMPORTANT]
> **Commercial & Enterprise Licensing (`BUSL-1.1`):** Free for personal, academic, evaluation, and commercial use under **$1M** revenue/funding. Running at **>= $1M** or offering a **hosted API**? **[Book a 15-min call](https://calendly.com/lorenzo-padoan-scrapegraphai/sfumato-ai-license)** · **[enterprise@scrapegraphai.com](mailto:enterprise@scrapegraphai.com)** · [ENTERPRISE.md](ENTERPRISE.md)

<p align="center">
  <img alt="seppia streaming Qwen4-35B-A3B UD-IQ4_XS at 804.2 tok/s in 1x real-time on one RTX 4090" src="docs/assets/seppia-demo-qwen4-1m-804tps-41ms.gif" width="100%">
  <br><sub>1x real-time on one 24 GiB RTX 4090: Qwen4-35B-A3B UD-IQ4_XS + DFlash2 + W4A8 Vision in 20.6 GiB VRAM — 804.2 tok/s, 41 ms TTFT (<a href="docs/assets/seppia-demo-qwen4-1m-804tps-41ms.mp4">MP4</a>).</sub>
</p>

---

## Supported Models
- [Qwen4-35B-A3B](#qwen4-35b-a3b)
- [Qwen3.6-35B-A3B](#qwen36-35b-a3b)
- [NemoChonk-Nano-95B-A7B](#nemochonk-nano-95b-a7b)
- [Muse-Glimmer-1.5-30B](#muse-glimmer-15-30b)
- [Inkling-2-Mini](#inkling-2-mini)

## Benchmarks
All tables use SHA-256-sealed [`truetok`](https://github.com/chenwainuo/truetok) `eval --tier core` receipts against `seppia serve`. `Quality` is the 5-suite mean pass rate, `Solo tok/s` is the 4-suite streaming decode mean, `Prefill tok/s` and `Cache TTFT` are RULER long-context metrics, and `C=4` / `C=8` are multi-thread aggregate throughput. `seppia bench` is our separate built-in offline throughput harness without HTTP; use `truetok` for end-to-end serving comparisons.

## Qwen4-35B-A3B
[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B): 35B MoE hybrid Gated DeltaNet + full-attention VLM with host-streamed PLE; supports NVFP4, FP8, GGUF, Safetensors, EXL3, Vision, MTP, and Hybrid DFlash2+Suffix.

**Recommended quants:** 3090/4090 [`UD-IQ4_XS`](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) with `kv=int8` · 5090/PRO 6000 [`NVFP4`](https://huggingface.co/nvidia/Qwen4-35B-A3B-NVFP4) or [`FP8`](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) with `dense=fp8,kv=fp8` · Drafter [`DFlash2`](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2).

```bash
# Speed
seppia serve nvidia/Qwen4-35B-A3B-NVFP4 --drafter hybrid --drafter-path ./Qwen4-35B-A3B-DFlash2 --quant dense=fp8,kv=fp8 --ctx 140000
# Quality
seppia serve Qwen/Qwen4-35B-A3B-FP8 --drafter hybrid --drafter-path ./Qwen4-35B-A3B-DFlash2 --quant kv=fp8 --ctx 140000
# GPU poor 😭
seppia serve ./Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf --vram-budget 12gb --quant kv=seal2 --embed-host --ctx auto
```
### Benchmark
| GPU | Quant | Quality | Solo tok/s | Prefill tok/s | Cache TTFT | C=4 tok/s | C=8 tok/s | VRAM |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| RTX 3090 | [`UD-IQ4_XS`](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | 81.1% | 529.0 | 8,760 | 37.2 ms | 662.4 | 718.0 | 23.0 GiB |
| RTX 4090 | [`UD-IQ4_XS`](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | 81.1% | 707.7 | 18,410 | 26.3 ms |