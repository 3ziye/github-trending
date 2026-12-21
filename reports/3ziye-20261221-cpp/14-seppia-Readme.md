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
| <a href="#benchmarks"><b>Benchmarks</b></a> | <a href="#seppia-serve"><b>Serve &amp; UI</b></a> | <a href="#concurrency"><b>Concurrency</b></a> | <a href="#kv-cache-quantization--l1l2l3-tiering"><b>KV Cache</b></a> | <a href="#quickstart"><b>Quickstart</b></a> | <a href="#build"><b>Build</b></a> | <a href="docs/CLI.md"><b>CLI</b></a> | <a href="#license"><b>License</b></a> |
</p>

<p align="center">
  <b>Anthropic banned us for building this, so we use Gemini Neon.</b><br><br>
  <img alt="Anthropic account ban email" src="docs/assets/anthropic-ban.jpeg" width="300">
</p>

`seppia` is a single-binary C++20/CUDA LLM inference engine — no Python, no PyTorch, no external runtime stack, verified at `0` register spills and `0.00 MiB` VRAM leak. Sibling project: [sfumato-ai/tela](https://github.com/sfumato-ai/tela).

- **Supported Model Families:**
  - **Qwen4** ([`Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B) — NVFP4, FP8, GGUF, Safetensors, EXL3; MTP, DFlash2, Vision)
  - **Qwen3.5 / Qwen3.6** ([`Qwen3.6-35B-A3B`](https://huggingface.co/Qwen/Qwen3.6-35B-A3B) — NVFP4, FP8, GGUF, Safetensors; DFlash2, Vision)
  - **Mistral 5 / NemoChonk** ([`NemoChonk-Nano-95B-A7B`](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) — MXFP4, GGUF; MTP, Vision, Hybrid Spilled MoE)
  - **Inkling-2** ([`Inkling-2-Mini`](https://huggingface.co/thinkingmachines/Inkling-2-Mini) — NVFP4, MXFP8, EXL3, GGUF; DSpark, DFlash2)
- **Supported GPUs:** NVIDIA RTX 30 / 40 / 50 series (`sm_86` Ampere, `sm_89` Ada Lovelace, `sm_120` / `sm_120a` Blackwell, RTX PRO 6000, and `sm_121` DGX Spark). Release installers ship `sm_86`/`sm_89`/`sm_120` fatbins — build from source with `--preset sm121` for DGX Spark (or `-DCMAKE_CUDA_ARCHITECTURES=80` for A100). `sm_75` (Turing / RTX 20 / T4) is not supported.

> We are shipping like crazy, we will introduce bugs, regression and fix them on the clock - we are in beta, till we hit v1.0.0 do not consider it stable but workable - love you guys 💝

> [!IMPORTANT]
> **Commercial & Enterprise Licensing (`BUSL-1.1`):** Free for personal, academic, evaluation, and commercial use under **$1M** revenue/funding. Running at **>= $1M** or offering a **hosted API**? **[Book a 15-min call](https://calendly.com/lorenzo-padoan-scrapegraphai/sfumato-ai-license)** · **[enterprise@scrapegraphai.com](mailto:enterprise@scrapegraphai.com)** · [ENTERPRISE.md](ENTERPRISE.md)

<p align="center">
  <img alt="seppia streaming Qwen4-35B-A3B UD-IQ4_XS at 804.2 tok/s in 1x real-time on one RTX 4090" src="docs/assets/seppia-demo-qwen4-1m-804tps-41ms.gif" width="100%">
  <br><sub>1x real-time on one 24 GiB RTX 4090: Qwen4-35B-A3B UD-IQ4_XS + DFlash2 + W4A8 Vision in 20.6 GiB VRAM — 804.2 tok/s, 41 ms TTFT (<a href="docs/assets/seppia-demo-qwen4-1m-804tps-41ms.mp4">MP4</a>).</sub>
</p>

---

## Benchmarks

All `v0.8.0` runs use CUDA Graphs + Mega-Graph on, `0` register spills across `sm_86`/`sm_89`/`sm_120a` (`cu128` & `cu134`), `0.00 MiB` VRAM leak, `temperature=0.0`, and [`Francesco/llm-serving-bench`](https://huggingface.co/datasets/Francesco/llm-serving-bench) `v3.3` ([`benchmark/bench.py`](benchmark/bench.py), full JSONs in [`benchmark/metrics.json`](benchmark/metrics.json)). All throughput numbers are **tok/s**.

### Qwen4-35B-A3B — RTX 4090 (`sm_89`, 24 GiB, `UD-IQ4_XS`)

<p align="center">
  <img src="docs/assets/fig_qwen4_4090_competitors.png" alt="Qwen4-35B-A3B RTX 4090 Decode and Cold Prefill Benchmark (seppia v0.8.0)" width="100%">
</p>

| Mode | KV | Ctx | All Short+Code | Math | Code (HE) | Agent | 16K Prefill | 224K Prefill | 224K Decode |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **`Hybrid DFlash2+Suffix`** | `int8` | 262K | **579.4** | 793.3 | **1,108.4** | 443.8 | 19,342 | 17,231 | 461.6 |
| **`Hybrid DFlash2+Suffix`** | `seal2` | 512K | 564.0 | **835.0** | 904.8 | **483.3** | 18,817 | 16,025 | **470.5** |
| **Native `MTP`** | `int8` | 262K | 468.6 | 559.7 | 823.4 | 411.8 | 19,538 | 17,360 | 416.1 |
| **Plain** | `int8` | 262K | 253.7 | 256.5 | 257.1 | 240.4 | **19,723** | **17,752** | 229.2 |
| `Strata 0.1.75.1` `MTP` | `int8` | 262K | 313.6 | 331.0 | 429.1 | 285.0 | 8,850 | 8,448 | 233.4 |

### Qwen4-35B-A3B — RTX 3090 (`sm_86`, 24 GiB, 350 W, `UD-IQ4_XS`)

<p align="center">
  <img src="docs/assets/fig_qwen4_3090_competitors.png" alt="Qwen4-35B-A3B RTX 3090 Decode and Cold Prefill Benchmark (seppia v0.8.0)" width="100%">
</p>

| Mode | KV | Ctx | All Short+Code | M