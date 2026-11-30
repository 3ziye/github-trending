![Waifu2x AI Image Upscaler for Windows](assets/banner.png)

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="MIT License">
  <img src="https://img.shields.io/badge/Platform-Windows-blue.svg" alt="Windows Platform">
  <img src="https://img.shields.io/badge/AI-Image%20Upscaling-purple.svg" alt="AI Image Upscaling">
  <img src="https://img.shields.io/badge/Acceleration-Vulkan-orange.svg" alt="Vulkan GPU Acceleration">
  <img src="https://img.shields.io/badge/Framework-ncnn-brightgreen.svg" alt="ncnn Framework">
  <img src="https://img.shields.io/badge/Price-Free-success.svg" alt="Free Software">
</p>

**Waifu2x AI Image Upscaler for Windows** is a free, open-source AI image enhancement and photo upscaling application that uses deep learning to enlarge images, reduce noise, and recover visual details. Designed for anime artwork, illustrations, digital graphics, and photographs, it delivers GPU-accelerated image processing without requiring CUDA, complicated dependencies, or a command-line interface for everyday use.

## ⬇️ Installation

**Download the Windows application**

1. Open the repository's [Releases](https://github.com/Red2076-arch/waifu2x-image-upscaler-windows/releases) page.
2. Download the latest release archive **`Waifu2x AI Image Upscaler for Windows 4.1.5.zip`**.
3. Extract the archive into a folder of your choice.
4. Keep **`Waifu2x AI Image Upscaler for Windows 4.1.5.exe`** and `libvlc.dll` together in that folder.
5. Double-click **`Waifu2x AI Image Upscaler for Windows 4.1.5.exe`** to launch the application.


## ✨ Features

- 🧠 **AI Image Super Resolution** — Enlarge low-resolution images with neural network image enhancement while preserving important visual details.
- 🚀 **Vulkan GPU Acceleration** — Take advantage of compatible Intel, AMD, and NVIDIA graphics cards for fast AI image processing.
- 🧹 **Intelligent Image Denoising** — Remove compression artifacts, grain, and unwanted visual noise using configurable AI denoising levels.
- 🔍 **High-Quality Image Upscaling** — Choose 2x, 4x, and higher supported scaling factors to create larger images from smaller originals.
- 🎨 **Anime and Photo Enhancement** — Improve anime illustrations, manga artwork, digital drawings, textures, and photographic images.
- ⚡ **Batch Image Processing** — Process image collections and entire directories instead of converting files individually.
- 💻 **Portable Windows Application** — Run image enhancement without installing CUDA, Caffe, or additional neural network runtime environments.
- 🖥️ **Multi-GPU Compatibility** — Support different Vulkan-compatible graphics devices, including Intel, AMD, and NVIDIA hardware.
- ⚙️ **Flexible Processing Controls** — Configure models, GPU selection, tile sizes, processing threads, and output formats.
- 📦 **Multiple Image Formats** — Work with popular JPG, PNG, and WebP images using flexible output settings.

## 🖼️ Overview

![Features](assets/features.png)

The application combines neural network image super resolution with Vulkan-powered GPU inference to make image enhancement accessible on a wide range of Windows computers.

Whether you are restoring small illustrations, preparing artwork for high-resolution displays, or improving compressed images, the processing pipeline provides configurable controls for balancing image quality, memory consumption, and performance.

### Supported Hardware

| Hardware | Acceleration |
|---|---|
| NVIDIA Graphics | Vulkan |
| AMD Graphics | Vulkan |
| Intel Graphics | Vulkan |
| Other compatible GPUs | Vulkan |
| CPU processing | Available through supported CPU mode |

**Note:** GPU acceleration depends on Vulkan compatibility and the installed graphics drivers. Actual processing speed varies with GPU performance, image dimensions, model selection, and available memory.

### Supported Image Formats

| Format | Input | Output |
|---|---|---|
| JPG / JPEG | Yes | Yes |
| PNG | Yes | Yes |
| WebP | Yes | Yes |

## 🚀 Usage

Enhance an image using the following workflow:

1. Open the application and select an image or image directory.
2. Choose an AI enhancement model suitable for your image.
3. Set the desired upscale factor, such as 2x or 4x.
4. Adjust the noise reduction level if the source image contains artifacts.
5. Select your preferred output format and destination.
6. Start processing and wait for the enhanced image to be generated.

### Recommended Settings

| Use Case | Upscale | Denoise |
|---|---:|---:|
| Clean anime artwork | 2x | 0 |
| Noisy illustrations | 2x | 1–2 |
| Compressed images | 2x | 2 |
| Detailed artwork | 4x | 0–1 |
| Images requiring no denoising | 2x | -1 |

These are starting points rather than universal presets. Experiment with different settings to find the best result for each source image.

### Advanced Command-Line Usage

For automation, scripting, and batch processing, the underlying processing executable also supports command-line options.

Example:

```powershell