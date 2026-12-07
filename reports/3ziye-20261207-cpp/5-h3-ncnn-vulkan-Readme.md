# MiniMax-H3 ncnn Vulkan

:exclamation: :exclamation: :exclamation: More features and optimizations in progress

![CI](https://github.com/nihui/h3-ncnn-vulkan/workflows/CI/badge.svg)
![download](https://img.shields.io/github/downloads/nihui/h3-ncnn-vulkan/total.svg)

ncnn implementation of [MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3) for video and stereo audio generation from text, keyframes or multimodal references.

h3-ncnn-vulkan uses [ncnn project](https://github.com/Tencent/ncnn) as the universal neural network inference framework.

## Features

<table>
<tr>
<td>

- **BF16** text encoder and DiT, FP32 vision and VAEs
- **Vulkan** GPU acceleration
- **Portable** standalone executable
- **No** CUDA, PyTorch, Python or FFmpeg dependency for inference
- Automatic weight streaming and tiled video VAE inference

</td>
<td>

- Text, first and last frames, or multimodal references
- **Dynamic** resolution and frame count
- **Stereo audio** generation
- Intermediate keyframes for longer videos
- **LoRA** adapters, portable modulation banks and optional rough modes
- Lossy **WebM** and lossless **Matroska** output

</td>
</tr>
</table>

minimax-h3 text-to-video 832x480, 124 frames, 14GiB RAM budget
|dit transformer 2nd step(s/it) less is better|RX9060XT|RTX3060|
|:-:|:-:|:-:|
|stable-diffusion.cpp (vulkan) 20261127|83.81|375.59|
|h3-ncnn-vulkan 20261205|39.32|82.57|

minimax-h3 FL2VA 832x480, 56 frames, 14GiB RAM budget
|dit transformer step(s/it) less is better|RX9060XT|
|:-:|:-:|
|stable-diffusion.cpp (vulkan) 20261127|46.19|
|h3-ncnn-vulkan 20261205 rough-mode 0|20.55|
|h3-ncnn-vulkan 20261205 rough-mode 1|19.35|
|h3-ncnn-vulkan 20261205 rough-mode 2|19.16|
|h3-ncnn-vulkan 20261205 rough-mode 3|16.68|

The h3-ncnn-vulkan timings use the 50-point schedule, a 14 GiB RAM limit with swap disabled, and VRAM budgets of 15,872 MiB on RX 9060 XT and 11,776 MiB on RTX 3060. FL2VA timings are the mean of the third and fourth DiT forwards.

## Download

Download the Linux x86-64 (glibc 2.28 or newer), macOS universal (Apple silicon and Intel), or Windows x86-64 ZIP from [GitHub Releases](https://github.com/nihui/h3-ncnn-vulkan/releases). For a local build, see [Build from Source](#build-from-source).

The release workflow builds all three packages from source and collects them in a draft release. [Release workflow](.github/workflows/release.yml)

### prepare model files

Place the downloaded `models/` directory next to `h3-ncnn-vulkan` (`h3-ncnn-vulkan.exe` on Windows). Run the examples from the package root. To use the command as written, add the package root to your `PATH` in the current shell:

- Linux and macOS: `export PATH="$PWD:$PATH"`
- Windows (PowerShell): `$env:Path = "$PWD;$env:Path"`

The default model path is `models/h3`. Set `-m` to use a different model directory.

```
h3-ncnn-vulkan
models/
    h3/
        LICENSE
        NOTICE
        processor/
        text_encoder/
        vae/
        audio_vae/
        transformer/
```

Download the files for text-to-video-and-audio (T2VA) from the package root. The default 50-point schedule uses the prepared BF16 modulation bank. This set takes about 128 GB. [h3 model folder(huggingface)](https://huggingface.co/nihui-szyl/h3-ncnn/tree/main/h3) or [h3 model folder(modelscope)](https://www.modelscope.cn/models/nihuisyzl/h3-ncnn)

```shell
hf download nihui-szyl/h3-ncnn --local-dir models \
    --include 'h3/LICENSE' \
    --include 'h3/NOTICE' \
    --include 'h3/processor/*' \
    --include 'h3/text_encoder/*' \
    --include 'h3/vae/decoder.ncnn.*' \
    --include 'h3/audio_vae/decoder.ncnn.*' \
    --include 'h3/transformer/fl2va/transformer-core.ncnn.*' \
    --include 'h3/transformer/fl2va/fixed-build/modulations.ncnn.*' \
    --include 'h3/transformer/fl2va/fixed-modulations-bf16-steps50-none.bin'
```

Keep the `fixed-build` files. The runtime uses them to validate the prepared bank and to compute modulations for other schedules. The [first generation example](#example-command) uses this download.

<details>
<summary>Additional model files for FL2VA, Ref2VA and LoRA</summary>

For FL2VA with one or two image keyframes, add the vision encoder, spatial VAE encoder and video bank. This adds about 2.9 GB to the T2VA download.

```shell
hf download nihui-szyl/h3-ncnn --local-dir models \
    --include 'h3/vision/*' \
    --include 'h3/vae/encoder_spatial.ncnn.*' \
    --include 'h3/transformer/fl2va/fixed-modulations-bf16-steps50-video.bin'
```

For the Ref2VA example with an image and audio, add the Ref2VA core, producer and matching bank alongside the encoders. This adds about 70 GB to the T2VA download.

```shell
hf download nihui-szyl/h3-ncnn --local-dir models \
    --include 'h3/vision/*' \
    --include 'h3/vae/encoder_spatial.ncnn.*' \
    --include 'h3/audio_vae/encoder.ncnn.*' \
    --include 'h3/transformer/ref2va/transformer-core.ncnn.*' \
    --include 'h3/transformer/ref2va/fixed-build/modulations.ncnn.*' \
    --include 'h3/transformer/