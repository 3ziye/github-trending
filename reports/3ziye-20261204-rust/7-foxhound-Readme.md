# foxhound

foxhound is a compatibility layer that runs Xbox Series (GDK) executables on Windows PCs. It is a fork of an
open-source layer (see *Credits*). It does not emulate the console's processor: an x64 executable runs on the PC's
processor, and the layer stands in for the console platform around it:

- **Loader**: maps the executable and its DLLs, binds their imports to the layer's own implementations, and runs the
  few instructions of the console's processor (Zen 2) that a PC's processor may lack.
- **Graphics**: implements the console's Direct3D 12 variant on the PC's Direct3D 12, and translates the console GPU's
  native shader code (RDNA 2 instructions) into DXIL. Console memory the GPU reads is mirrored into host resources.
  Optional: NVIDIA DLSS and frame generation through Streamline, AMD FSR through FidelityFX.
- **Memory and system**: the console's memory APIs (physical pages, mappings, placeholders), files and storage
  (including DirectStorage requests), threads and timing, users, saves, packages.
- **Audio and input**: the console's audio decoding and output, and its gamepad API on XInput, HID pads or keyboard
  and mouse.

Status: the layer has been developed and tested against one program so far, on NVIDIA RTX cards first. Much of the
platform is implemented only as far as that program uses it. What the layer needs to know about one program (where
its patches go, which of its shaders play which role, the tables its texture format needs) lives in a **title
profile** kept outside this repository (see *Title profiles*). Without one the layer still runs, with less: the
launcher greys the choices that need one, Play names them before it starts, and the log lists what is off.
Measurements and known faults: [docs/status.md](docs/status.md).

> **This repository contains no game files, code or assets**, and none are distributed with its releases. The layer
> runs only files you already have the right to use. foxhound is not affiliated with or endorsed by Microsoft/Xbox,
> NVIDIA, AMD or any game's developer or publisher. Official downloads come only from this repository's
> [Releases](https://github.com/readmet3xt-lab/foxhound/releases); bundles elsewhere that include game files are
> not ours. See [What is and is not here](#what-is-and-is-not-here) and [docs/asset-policy.md](docs/asset-policy.md).

## What you need

| | |
|---|---|
| Windows | **Windows 11**, or **Windows 10** 22H2 with Microsoft's newer Direct3D 12 runtime (the launcher offers to fetch it: see *Troubleshooting*). Linux with Proton or Wine: see *Troubleshooting*; not tested by us |
| Graphics card | Direct3D 12 with Shader Model 6.6 and mesh shaders. **NVIDIA GeForce RTX**: what it is developed and tested on (a 12 GB RTX card); DLSS needs an RTX card, DLSS frame generation RTX 40 or later. **AMD Radeon**: runs; the defaults are chosen for NVIDIA, so expect more faults; FSR takes DLSS's place. **Intel Arc**: not tested by us |
| Driver | a current one. The layer asks for no particular version; for DLSS, Streamline checks the driver and the log says what it needs (with hardware-accelerated GPU scheduling on for frame generation) |
| RAM | **32 GB recommended, 16 GB minimum** (the launcher then picks the lighter Series S profile). RAM and page file together at least **52 GB**, or a page file that Windows manages (the default): a run commits about 48 GB |
| CPU | x64 with AVX2. Both the processor and the card set the frame rate: the layer prepares each frame's work on the processor, and the card has to draw it |
| Disk | an SSD, and about **10 GB free** for the caches (translated shaders and compiled pipelines; the launcher's "Cache folder" row moves them) |

## Quick start

No tools and no build: about 10 minutes.

1. **Download** `foxhound-windows-x64.zip` from the [latest release](https://github.com/readmet3xt-lab/foxhound/releases)
   and unpack the **whole** zip into one folder. It holds `Foxhound.exe` (the launcher), `victory.exe` (the layer), a
   README and the licence. No game files and nothing of NVIDIA's or AMD's are in it.
2. **Start `Foxhound.exe`.** Windows may warn about an unknown publisher (the programs are not signed): "More info",
   then "Run anyway". The release notes give each file's SHA-256 (see *Troubleshooting* for antivirus warnings).
3. **Choose the program's folder.** The first start asks once for the folder that holds the program's `.exe` (a
   folder above it is found too), puts a "Foxhound" shortcut on the desktop and offers **Recommended settings**: it
   looks at your card, monitor, RAM and processor, shows what it would set, and sets it after a yes.
4. **For DLSS (NVIDIA RTX):** NVIDIA's licence does not let us ship Streamline, so download
   `streamline-sdk-v2.14.16.zip` from <https://github.com/NVIDIA-RTX/Streamline/releases>, unpack it anywhere, and in
   the launcher press the button in the **Streamline folder** row and choose the unpacked folder (or its `bin\x64`).
   A folder named `streaml