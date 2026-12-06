<h1 align="center">openset-llm</h1>

<p align="center"><b>Fast LLM inference on the hardware you already own. No GPU. 8 GB of RAM.</b></p>

<p align="center">First model: a 27B LLM at 17–20 tokens per second on a CPU-only machine with 8 cores and 8 GB of RAM, about 4× the next-fastest engine we tested.</p>

<p align="center">
  <a href="https://github.com/opensetlabs"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/open-set-labs-dark.svg">
    <img src="docs/open-set-labs.svg" height="44" alt="Open Set Labs">
  </picture></a>
</p>

<p align="center">
  <a href="https://github.com/opensetlabs/openset-llm/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/opensetlabs/openset-llm?label=release&color=brightgreen"></a>
  <img alt="Licence: MIT" src="https://img.shields.io/badge/licence-MIT-blue">
  <img alt="Platform: Linux x86-64, AVX-512 or AVX2" src="https://img.shields.io/badge/platform-Linux%20x86--64%20%C2%B7%20AVX--512%20or%20AVX2-lightgrey">
  <img alt="API: OpenAI-compatible" src="https://img.shields.io/badge/API-OpenAI--compatible-brightgreen">
  <img alt="GPU: none" src="https://img.shields.io/badge/GPU-none-black">
  <img alt="RAM: 8 GB" src="https://img.shields.io/badge/RAM-8%20GB-black">
</p>

<p align="center">
  <img src="docs/race.gif" width="820" alt="Three engines answering the same prompt side by side on one 8 vCPU / 8 GB machine; this engine finishes first.">
</p>

```sh
curl -fsSL https://raw.githubusercontent.com/opensetlabs/openset-llm/main/get.sh | bash
openset-llm
```

<p align="center"><sub>Linux (or WSL2), an x86-64 CPU with AVX-512 (fastest) or AVX2, 8 GB of RAM. No clone and no compiler: it installs the engine already built, downloads the model (~7.3 GB), then opens a chat page. <a href="#quick-start">Details, Docker and building from source</a></sub></p>

**New since launch** (0.3.0 to 0.3.6, [release notes](https://github.com/opensetlabs/openset-llm/releases) · [changelog](CHANGELOG.md)):

- **One command to install**, with no clone and no compiler, and `openset-llm update` to move to the next release.
- **A prebuilt engine on every release**, checked against its checksum (`./install.sh --prebuilt` in a clone).
- **A container image on every release:** `ghcr.io/opensetlabs/openset-llm`, see [Run it locally](#run-it-locally).
- **Laptops and desktops without AVX-512** (Intel Core, AMD Zen 1 to 3) run on new 256-bit kernels, 3.5× the old
  path there ([measured](#cpus-without-avx-512)).
- **25 fixes from the community** in the engine, resume from disk, the installer and the benchmark tools, plus a
  [deployment guide](docs/deployment.md) (WSL2 memory, systemd service) and a
  [smoke test](scripts/smoke-test.sh) for a running server.

An LLM is not a sealed box. It is a stack of parts you can rewrite: matmul kernels, decoding, attention, caches. People
already rewire single neurons to change what a model does; we rewired the machinery underneath to change where it runs.
Do that, and a 27B model runs on the hardware the world already owns, ordinary CPUs, not just GPUs. Search,
extraction, agents and speech then run locally with no per-token fee, and products that never paid off at API prices do.

| **17–20 tok/s** | **4.2–4.3× / 5.9–6.1×** | **5.8×** | **no loss from the speed-ups** |
|---|---|---|---|
| one user, 8 vCPU / 8 GB Ice Lake Xeon | ik_llama.cpp / PrismML's llama.cpp fork, each in its fastest setting, on the same CPU | faster agent steps than ik_llama.cpp at 16k context (paired median; 55 s vs 314 s per step) | GSM8K 39/40 and 83.1 % coding pass@1: statistically the same with and without our latest speed-ups (the ternary model itself is PrismML's) |

**It fits where a 27B model usually does not.** Everything here runs in 8 GB of system memory with no GPU at all: no
video memory, no unified memory, nothing offloaded. A standard 4-bit build of the same Qwen3.8-27B is a 16–19 GB file,
which is why models of this size are normally run on a GPU or a 24–32 GB machine. (Another 26B model can be squeezed
into 8 GB at 1 bit per weight; we measured it on the same box: [Numbers](#numbers).) Mainline llama.cpp's own packing of
this ternary model is 7.63 GB and pages from disk on the same 8 GB machine ([measured](#numbers)); the file this engine
runs is 5.95 GB.

The race above in full: [▶ 45 s video](demo/race.mp4).

**Contents:** [Quick start](#quick-start) · [Numbers](#numbers) · [Which CPUs](#which-cpus-get-the-fast-path) ·
[Memory](#memory-budget-8-gb-machine) · [What is inside](#what-is-inside) · [Several requests at once](#several-requests-at-once---multi) ·
[Run it locally](#run-it-locally) · [In the cloud](#in-the-cloud) · [Limits](#limits) · [Reproduce](#reproduce) ·
[Contributing](#contributing) · [Licence](#licence)

openset-llm is an inference engine for ordinary CPUs; more models and more hardware will follow. Today it runs
Qwen3.8-27B, as PrismML's ternary [Bonsai-2-27B](https://huggingface.co/prism-ml/Ternary-B