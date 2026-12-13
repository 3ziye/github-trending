<h1 align="center">openset-llm</h1>

<p align="center"><b>Fast LLM inference on the hardware you already own. No GPU. 8 GB of RAM, or less.</b></p>

<p align="center">A 27B model at 17–20 tokens per second and a 9B model at 41–44, on a CPU-only machine with 8 cores and 8 GB of RAM.<br>That is 3 to 4 times the next-fastest engine we tested on the same box.</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#pick-your-model">Models</a> ·
  <a href="#use-it-from">Use it from</a> ·
  <a href="#benchmarks">Benchmarks</a> ·
  <a href="#documentation">Docs</a> ·
  <a href="#community">Community</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <a href="https://github.com/opensetlabs/openset-llm/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/opensetlabs/openset-llm?label=release&color=brightgreen"></a>
  <a href="https://github.com/opensetlabs/openset-llm/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/opensetlabs/openset-llm?style=flat&color=yellow"></a>
  <a href="https://github.com/opensetlabs/openset-llm/network/members"><img alt="GitHub forks" src="https://img.shields.io/github/forks/opensetlabs/openset-llm?style=flat&color=blue"></a>
  <a href="https://github.com/opensetlabs/openset-llm/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/opensetlabs/openset-llm?color=blueviolet"></a>
  <a href="LICENSE"><img alt="Licence: MIT" src="https://img.shields.io/badge/licence-MIT-blue"></a>
  <img alt="Platform: Linux x86-64, AVX-512 or AVX2" src="https://img.shields.io/badge/platform-Linux%20x86--64%20%C2%B7%20AVX--512%20or%20AVX2-lightgrey">
  <img alt="API: OpenAI-compatible" src="https://img.shields.io/badge/API-OpenAI--compatible-brightgreen">
  <img alt="GPU: none" src="https://img.shields.io/badge/GPU-none-black">
</p>

<p align="center">
  <img src="docs/race.gif" width="820" alt="Three engines answering the same prompt side by side on one 8 vCPU / 8 GB machine; this engine finishes first.">
</p>

```sh
curl -fsSL https://raw.githubusercontent.com/opensetlabs/openset-llm/main/get.sh | bash
openset-llm
```

<p align="center"><sub>Linux (or WSL2), an x86-64 CPU with AVX-512 (fastest) or AVX2. No clone and no compiler: it installs the engine already built, downloads the model, then opens a chat page. The default is the 27B model (8 GB of RAM); <a href="#pick-your-model">smaller ones</a> run in less.</sub></p>

| **17–20 tok/s** | **41–44 tok/s** | **4.2–4.3× / 3.1×** | **8 GB, no GPU** |
|---|---|---|---|
| 27B model, 8 vCPU / 8 GB Ice Lake Xeon | 9B model, 8 vCPU / 8 GB, new in 0.3.8 | vs ik_llama.cpp, same file and CPU: 27B / 9B | a usual 4-bit 27B file is 16–19 GB |

Where each number comes from, and how to measure your own machine: [Benchmarks](#benchmarks).

## What's new in 0.3.8

- **More models, one flag.** `--model 9b`, `4b`, `2b` and `27b-2.5` install next to the default 27B. Each keeps
  its own folder, so switching is instant and a failed download never costs you the model you had.
- **A 9B model at 41–44 tokens per second** on 8 cores, in 2.5 GB of memory: the fast tier for agents and
  extraction, and the first model here that fits inside a 4 GB memory limit.
- **Long context without the trade-off on small models:** on 8 GB the 9B keeps speculative decoding on up to
  32k tokens of context.
- `openset-llm install --model <id>` adds a model to a one-line install, and `openset-llm update` keeps the
  models you have.

Since launch (0.3.0 to 0.3.7): a one-command install with a prebuilt engine and `openset-llm update`, a container
image on every release, 256-bit kernels for CPUs without AVX-512 (3.5× the old path there), and dozens of fixes
from the community. [Release notes](https://github.com/opensetlabs/openset-llm/releases) · [Changelog](CHANGELOG.md)

## Pick your model

Every model is one of PrismML's ternary Bonsai models, run on this engine's kernels and served through the same
OpenAI-compatible API. Speeds are for one user on an 8 vCPU / 8 GB cloud machine, default settings, measured on
2026-12-09 ([method and every row](docs/models.md)).

| `--model` | Model | Download | RAM | Tokens per second | Coding pass@1 · GSM8K-40 | Pick it for |
|---|---|---|---|---|---|---|
| **`27b`** (default) | Bonsai 2 27B | 7.3 GB | 8 GB | **17–20** | 83.1 % · 39 / 40 | the best answers: chat, code, analysis |
| **`9b`** | Bonsai 2 9B | 4.7 GB | 4 GB | **41–44** | 72.5 % · 36 / 40 | agents, extraction, long documents; machines with less than 8 GB |
| `4b` | Bonsai 2 4B | 2.2 GB | 4 GB | 56–65 | 63.8 % · 37 / 40 | simple, high-volume work |
| `2b` | Bonsai 2 2B | 0.4 GB | 2 GB | 74–106 | 42.5 % · 31 / 40 | the smallest machines; routing, labelling |
| `27b-2.5` | Bonsai 2.5 27B | 6.2 GB | 8 GB | same as `27b` | 84.4 % · 38 / 40 | PrismML's newer 27B: level with `27b` on our tests, [two caveats](docs/models.md#quality) |

Each range is measured on 8 vCPU /