<div align="center">

<img src="assets/logo.png" width="40%" alt="Baidu Inc." />

</div>

<hr>

<h1 align="center">Unlimited SVG Works</h1>

<div align="center">
  <a href="https://github.com/baidu/Unlimited-SVG">
    <img alt="GitHub" src="https://img.shields.io/badge/GitHub-Code-181717?logo=github&logoColor=white" />
  </a>
  <a href="https://huggingface.co/baidu/Unlimited-SVG">
    <img alt="Hugging Face" src="https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Model-ffc107?color=ffc107&logoColor=white" />
  </a>
  <a href="https://Unlimited-SVG.github.io" target="_blank">
    <img alt="Blog" src="https://img.shields.io/badge/Blog-Unlimited--SVG-5B5BD6?logo=gitbook&logoColor=white" />
  </a>
  <a href="https://x.com/Baidu_Inc" target="_blank">
    <img alt="Twitter Follow" src="https://img.shields.io/badge/Twitter-Baidu Inc.-white?logo=x&logoColor=white" />
  </a>
</div>

<h3 align="center">Unlimited SVG Works: Trace On — Projection of Visual Worlds into SVG-Anything.</h3>

<div align="center">


<img src="assets/unlimited-svg-case-studies.gif" width="100%" alt="Unlimited-SVG case studies" />

</div>


## Release

- [2026/12/01] 🤝 Thanks to [AK](https://x.com/_akhaliq) and [Hugging Face](https://huggingface.co/) for creating a demo for us. It is now available at [Hugging Face Spaces](https://huggingface.co/spaces/akhaliq/Unlimited-SVG-ZeroGPU).
- [2026/12/01] 🤝 Thanks to the [ModelScope community](https://github.com/modelscope) for their support. Our model is now available at [ModelScope](https://modelscope.cn/models/baidu/Unlimited-SVG).
- [2026/12/01] 🚀 We present [Unlimited-SVG](https://github.com/baidu/Unlimited-SVG/), a multimodal model that redraws any image as a structured, editable SVG using just 0.5B activated parameters.

## Overview

Generating a complete SVG for a complex image often exceeds 10,000 tokens—a long-context regime where large models quickly become slow and prohibitive. Built on DeepSeek-OCR, Unlimited SVG breaks this bottleneck from both ends.

On the input side, DeepEncoder compresses an entire 2048 × 2048 image into just 1024 vision tokens while preserving fine details such as small text, thin strokes, and exact spatial coordinates—dramatically shrinking the visual prefix before decoding even begins.

On the decoding side, its mixture-of-experts (MoE) architecture activates only ~0.5B parameters per token. Minimal visual prefix meets sparse active compute: Unlimited SVG sustains real-time generation well past 10,000 tokens—making long-horizon, complex SVG conversion practical on a compact, locally deployable model rather than relying on heavy frontier APIs like GPT-6.2 Astra, Claude Fable 5.2 and Gemini 4 Argon.

## Inference

Run from the repository root on x86-64 Linux with `uv`, a compatible NVIDIA
driver, and a free BF16-capable GPU. Use the Hugging Face model `baidu/Unlimited-SVG`, which supports
2048 × 2048 global inference. Both examples use `ImageOps.pad` to resize
the long edge to 2048 pixels while preserving the aspect ratio, then center
the image on a gray **2048 × 2048** canvas without tiling. Transparent pixels
are composited onto white first, so images with alpha do not turn black.

### Temperature

Both examples run greedily by default (`do_sample=False` in Transformers,
`temperature=0` in vLLM) for deterministic output. Tune the sampling
temperature to the image type:

- **CAD, diagrams, charts, and other images that need exact detail
  consistency**: keep the temperature low (e.g., `0–0.3`) to preserve
  precise geometry and text.
- **Natural scenes and photos**: raise the temperature (e.g., `0.5–0.8`) to
  avoid repetitive loops and encourage more varied strokes.

To sample with Transformers, pass `do_sample=True` and a `temperature`
instead of the greedy override above; with vLLM, set `temperature` in the
request.

### Transformers

Install dependencies.

```bash
uv venv .venv-svg-hf --python 3.12
uv pip install --python .venv-svg-hf/bin/python \
  torch==2.6.0 torchvision==0.21.0 transformers==4.46.3 tokenizers==0.20.3 \
  safetensors==0.8.0 pillow==13.0.0 einops==0.8.2 addict==2.4.0 \
  easydict==1.14 accelerate==1.16.0 requests==2.34.2 \
  huggingface_hub==0.36.0
```

Save the following code as `infer_hf.py`.

```python
import re
import sys
from pathlib import Path
from tempfile import TemporaryDirectory
from xml.etree import ElementTree

import torch
from PIL import Image, ImageOps
from huggingface_hub import snapshot_download
from safetensors import safe_open
from safetensors.torch import load_file
from transformers import AutoModel, AutoTokenizer

model_name = "baidu/Unlimited-SVG"
image_path = sys.argv[1]


def flatten_alpha(image):
    """Composite transparent pixels onto white so they do not turn black."""
    if image.mode not in ("RGBA", "LA", "PA") and "transparency" not in image.info:
        return image.convert("RGB")
    rgba = image.convert("RGBA")
    white = Image.new("RGB", rgba.size, (255, 255, 255))
    white.paste(rgba, mask=rgba