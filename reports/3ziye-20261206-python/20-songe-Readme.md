<p align="center">
  <a href="https://souslabs.ai"><img src="https://souslabs.ai/assets/songe-banner-v1.gif" alt="Songe: a bed on the moon, and the command pip install songe"></a>
</p>

<h3 align="center">A training engine for your local model, on your own GPU while you are away.</h3>

<p align="center">
  <a href="#-install">Install</a> •
  <a href="#-how-it-works">How it works</a> •
  <a href="#-commands">Commands</a> •
  <a href="ROADMAP.md">Roadmap</a> •
  <a href="https://discord.gg/6bYCjyjr5z">Discord</a> •
  <a href="https://souslabs.ai">Website</a>
</p>

<p align="center">
  <a href="https://discord.gg/6bYCjyjr5z"><img src="https://img.shields.io/badge/Join_our_Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join our Discord" height="36"></a>
</p>

<p align="center">
  <a href="https://pypi.org/project/songe/"><img src="https://img.shields.io/pypi/v/songe.svg" alt="PyPI version"></a>
  <a href="https://pypi.org/project/songe/"><img src="https://img.shields.io/pypi/pyversions/songe.svg" alt="Python versions"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/sous-labs/songe.svg" alt="License: Apache-2.0"></a>
</p>

> **New · December 1, 2026.**
> - **Qwen3.8-Flash-Next:** train it on a single 32 GB GPU; its experts stay packed to 4 bits in system RAM.
> - **Several GPUs:** a Deep Dream splits the model's layers across your GPUs, using as few as hold it; choose which ones in the Deep Dream panel.
> - **Choose what your model learns:** the Deep Dream panel lists every lesson and the conversations it came from; turn lessons off or edit them before the Dream starts.
> - **Import previous lessons:** a new model can take the lessons your other models learned, and skips the ones it already follows.

> **New · November 30, 2026 · Frontier distillation.** With Frontier
> distillation on, Songe can use a frontier model you choose (any OpenAI-compatible API, or your Claude Code or
> Codex login) to help your local model learn overnight: it writes reference
> answers for practice and judges whether a new version does what you asked.
> Off by default; secrets are redacted and spending stops at a nightly budget.
> Turn it on with `songe distill on` or from the dashboard.

Songe is a training engine for the model you already run locally. It sits
between your agent and your model server as an OpenAI-compatible proxy and
records what happened. While the agent is idle, it fine-tunes a LoRA adapter
for your model: conversations → lessons → practice scenes → LoRA trained by
self-distillation → check on your own conversations → served only if better
than the version in use. vLLM, llama.cpp and mlx-lm load the adapter beside
the base model; LM Studio and Ollama get a merged copy. Everything stays on
your machine unless you enable the optional Frontier distillation.

Training requires an NVIDIA or AMD GPU (PyTorch) or Apple Silicon (MLX);
without one, Songe proxies and records only.

## ✨ Highlights

- **Learns from how you work.** Your corrections, stated preferences and the
  tools' errors become lessons for your own model.
- **Two kinds of Dreams.** A Quick Dream adds your preferences to the model's
  instructions in minutes; a Deep Dream trains the model itself while you
  are away.
- **Safe by default.** A new version is used only if it does better on your
  own conversations; one click goes back to any earlier version.
- **Stays out of the way.** Runs only when your agent is quiet, memory is free
  and the battery is fine, and stops the moment you are back.
- **Private.** No account, no telemetry, no cloud unless you opt in.
  Keys and passwords in a conversation are never learned.
- **Frontier distillation (optional).** `songe distill on` lets the nightly
  Dream learn with a frontier model: through an API you choose, or the Claude
  Code or Codex you are already logged in to. It judges the check and writes
  reference answers your model rewrites in its own words; secrets are
  redacted, and spending or calls stop at a nightly budget. Songe never runs
  your tools.

## 📥 Install

With [uv](https://docs.astral.sh/uv/) or [pipx](https://pipx.pypa.io/) (Python 3.11 or later):

```sh
uv tool install songe        # or: pipx install songe
songe init
```

No uv or pipx yet? Either installs in one line:

```sh
curl -LsSf https://astral.sh/uv/install.sh | sh    # uv (or: brew install uv)
brew install pipx                                  # pipx on macOS (Debian/Ubuntu: sudo apt install pipx)
```

Both give Songe its own environment in a lasting place, which its
background service needs.

**NVIDIA (Linux, Windows) or AMD (ROCm: Linux):** install as above. `songe
init` finds the GPU, shows the PyTorch install it needs (the CUDA wheel
matching your driver, or the ROCm wheel matching `/opt/rocm`) and installs it
in Songe's own environment. Installing into your own environment instead: put `torch` from
the PyTorch index for your machine first, then `pip install 'songe[cuda]'` or
`'songe