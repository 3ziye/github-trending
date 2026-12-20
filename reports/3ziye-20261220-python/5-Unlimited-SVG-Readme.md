<p align="center">
  <a href="https://github.com/baidu/Unlimited-SVG"><img src="assets/logo.png" width="34%" align="middle" alt="Baidu | ERNIE" /></a>
  &emsp;
  <a href="https://unlimited-svg.github.io/#case-gallery"><img src="assets/unlimited-logo.jpg" width="13%" align="middle" alt="Unlimited SVG" /></a>
</p>

<hr>

<h1 align="center">Unlimited SVG Works</h1>

<div align="center">
<a href="https://trendshift.io/repositories/390540?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-390540" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/390540/daily?language=Python" alt="baidu%2FUnlimited-SVG | Trendshift" width="250" height="55"/></a>
</div>

<div align="center">
  <a href="https://github.com/baidu/Unlimited-SVG">
    <img alt="GitHub" src="https://img.shields.io/badge/GitHub-Code-181717?logo=github&logoColor=white" />
  </a>
  <a href="https://huggingface.co/baidu/Unlimited-SVG">
    <img alt="Hugging Face" src="https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Model-ffc107?color=ffc107&logoColor=white" />
  </a>
 <a href="https://modelscope.cn/models/baidu/Unlimited-SVG">
   <img src="https://img.shields.io/badge/ModelScope-Model-624aff?logo=modelscope" />
 </a>
</div>

<div align="center">
  <a href="https://Unlimited-SVG.github.io" target="_blank">
    <img alt="Blog" src="https://img.shields.io/badge/Blog-Unlimited--SVG-5B5BD6?logo=gitbook&logoColor=white" />
  </a>
  <a href="https://arxiv.org/abs/2612.24780">
    <img alt="arXiv" src="https://img.shields.io/badge/arXiv-Technical Report-b31b1b?logo=arxiv&logoColor=white" />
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

- [2026/12/16] 📊 We introduce [**Unlimited SVG Bench**](https://github.com/ernie-research/Unlimited-SVG-Bench), an image-to-SVG benchmark featuring **500 images across 15 categories**, **22,796 fine-grained visual checks**, and **multimodal roundtable evaluation** to assess visual fidelity and semantic accuracy.
- [2026/12/16] 📄 Our paper is now available on [arXiv](https://arxiv.org/abs/2612.24780).
- [2026/12/01] 🤝 Thanks to [AK](https://x.com/_akhaliq) and [Hugging Face](https://huggingface.co/) for creating a demo for us. It is now available at [Hugging Face Spaces](https://huggingface.co/spaces/akhaliq/Unlimited-SVG-ZeroGPU).
- [2026/12/01] 🤝 Thanks to the [ModelScope community](https://github.com/modelscope) for their support. Our model is now available at [ModelScope](https://modelscope.cn/models/baidu/Unlimited-SVG).
- [2026/12/01] 🚀 We present [Unlimited-SVG](https://github.com/baidu/Unlimited-SVG/), a multimodal model that redraws any image as a structured, editable SVG using just 0.5B activated parameters.

## Overview

Generating a complete SVG for a complex image often exceeds 10,000 tokens—a long-context regime where large models quickly become slow and prohibitive. Built on DeepSeek-OCR, Unlimited SVG breaks this bottleneck from both ends.

On the input side, DeepEncoder compresses an entire 2048 × 2048 image into just 1024 vision tokens while preserving fine details such as small text, thin strokes, and exact spatial coordinates—dramatically shrinking the visual prefix before decoding even begins.

On the decoding side, its mixture-of-experts (MoE) architecture activates only ~0.5B parameters per token. Minimal visual prefix meets sparse active compute: Unlimited SVG sustains real-time generation well past 10,000 tokens—making long-horizon, complex SVG conversion practical on a compact, locally deployable model rather than relying on heavy frontier APIs like GPT-6.2 Astra, Claude Fable 5.2 and Gemini 4 Argon.

## Unlimited SVG Bench

Unlimited SVG scores **68.6/100** on [Unlimited SVG Bench](https://arxiv.org/abs/2612.24780), ranking **third among eight models** behind GPT-6.2 Astra (77.7) and Gemini 4 Carbon (76.4). Across the five visual dimensions, Unlimited SVG achieves its highest pass rate on layout (87.0%) and its lowest on attributes (60.8%).

Higher scores are better across all columns. Bold scores mark the best result for each metric.

| Model | Role | Overall (95% CI) | Visual P (/100) | LPIPS (/25) | PSNR (/25) | Attr. | Action | Layout | Scene | Rel. |
| :--- | :---: | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6.2 Astra | R | **77.7** [76.6, 78.7] | 85.0 | **19.2** | **16.0** | 79.2 | 89.0 | **93.4** | 79.8 | 85.7 |
| Gemini 4 Carbon | R | 76.4 [75.5, 77.3] | **88.0** | 18.2 | 14.2 | **84.4** | **90.1** | 92.8 | **84.2** | **89.7** |
| **Unlimited SVG** | Ours | 68.6 [67.5, 69.7] | 70.9 |