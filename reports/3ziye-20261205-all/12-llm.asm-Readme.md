<div align="center">

# llm.asm

### Beyond Linux. Beyond CUDA. Beyond the Operating System.

**A self-evolving Ring-0 AI operating system and GPU inference engine written in pure x86-64 NASM and hand-assembled NVIDIA Ampere SASS.**  
Boots straight onto an RTX 3090 from UEFI with **zero Linux, zero CUDA, zero NVIDIA driver, and zero `libc`** — running **`Qwen4-35B-A3B`** (`64K` context in `22 GB` VRAM) while writing, compiling, and hot-reloading live Ring-0 C apps in a split-pane framebuffer as you interact with them.

[![Architecture](https://img.shields.io/badge/arch-x86--64%20NASM%20%2B%20SM86%20SASS-38bdf8?style=flat-square)](00-engine/)
[![Boot](https://img.shields.io/badge/boot-UEFI%20Ring--0%20%7C%20Zero%20Linux-4ade80?style=flat-square)](00-engine/baremetal/)
[![Dependencies](https://img.shields.io/badge/runtime%20deps-0%20libc%20%C2%B7%200%20CUDA%20%C2%B7%200%20Linux-22d3ee?style=flat-square)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-f59e0b?style=flat-square)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/alesha-pro/llm.asm?style=flat-square&color=a78bfa)](https://github.com/alesha-pro/llm.asm/stargazers)

[Flagship OS](#beyond-the-os-self-evolving-bare-metal-ai) · [Performance](#verified-bare-metal-performance) · [Architecture](#boot-to-gpu-to-app-architecture) · [Quick Start](#quick-start) · [What Else Is in This Repo](#what-else-is-in-this-repo) · [Ecosystem](#ecosystem) · [Contributing](#contributing)

<!-- Drop upcoming bare-metal Qwen4-35B-A3B live coding & hot-reload demo video/GIF here -->
<img src="assets/llm-asm-qwen4-cyberpunk.png" alt="llm.asm running Qwen4-35B-A3B bare-metal on RTX 3090 with live cyberpunk theme and nvtop GPU HUD" width="900" />

<sub><i>Live <code>1280x800</code> UEFI GOP framebuffer of <code>llm.asm</code> running <code>Qwen4-35B-A3B</code> at <b>149.0 tok/s</b> (<code>PEAK 150.6</code>) with live <code>set_theme(preset=cyberpunk)</code> + <code>nvtop</code> GPU HUD, <code>22398 / 24576 MiB</code> VRAM, <code>x86-64 Ring0 (ZERO OS)</code>, and <code>192.168.1.204:8080 [e1000]</code>.</i></sub>

</div>

---

## Beyond the OS: Self-Evolving Bare-Metal AI

Modern AI stacks pull in gigabytes of Linux, Python, PyTorch, CUDA runtime, and kernel drivers before generating a single token. **`llm.asm`** replaces the entire stack with bare metal: a UEFI Ring-0 executable in x86-64 assembly that brings up the GPU from cold silicon, runs a **35B Mixture-of-Experts model** locally, and lets the model modify the live OS and build native apps while you use it.

<table>
<tr>
<td width="50%" valign="top">

### Zero Stack, Cold Silicon to Tokens
- **No Linux, No CUDA, No `nvidia.ko`, No `libc`:** Pure UEFI x86-64 Ring-0 bootloader ([`loader.asm`](00-engine/baremetal/loader.asm)) initializes private page tables, PCIe BAR0, VBIOS `FWSEC-FRTS`, SEC2, R610 GSP-RM firmware, Ampere `GMMU v2`, and `0xC7C0` Compute / `0xC7B5` DMA channels.
- **Hand-Assembled `SM86` SASS:** `26,641` custom 128-bit Ampere SASS instruction slots with **`0` scheduler violations** across DP4A quantized GEMV, HMMA/IMMA Tensor Core prefill, Gated DeltaNet recurrence, split-K attention, and MoE kernels ([`qwen35-moe/`](00-engine/kernels/sm86/qwen35-moe/)).
- **`64K` Context in `22 GB` VRAM:** Streams **`Qwen4-35B-A3B`** (`UD-IQ4_XS` + `11 GiB` PLE N-gram table via `EFI_BLOCK_IO_PROTOCOL`, MTP `blk.40`, 4-stream Hyper-Connections) with a **`65,536`-token FP16 KV cache** inside **`22,398 / 24,576 MiB`** on a single `RTX 3090`.

</td>
<td width="50%" valign="top">

### Self-Evolving Ring-0 OS & Agent Harness
- **Built-In Tiny C Compiler & RAM-FS:** Compiles a Standard-C subset (`<os.h>` canvas API) in `<1 ms` directly in Ring-0 RAM into bounds-checked 8-byte bytecode inside a `32 KiB` code / `32 KiB` data sandbox (`500,000`-step guard, [`tiny_c.inc`](00-engine/baremetal/os/tiny_c.inc)).
- **Atomic In-Place Hot-Reload:** The model calls `app_write`, `app_read`, `app_list`, and `app_run` across 16 RAM-FS slots ([`app_fs.inc`](00-engine/baremetal/os/app_fs.inc)). Compile errors never crash or overwrite a running app, while valid builds hot-reload live into the right pane.
- **Non-Blocking Split-Pane UI (~22 Hz Live Loop):** Left pane holds persistent chat; right pane hosts the `nvtop` GPU HUD (`F1`), RAM-FS App Launcher (`F2`), or running C/Web apps (`F3`, `464x664`). [`wm_bg_pump`](00-engine/baremetal/os/wm_split.inc) ticks active apps at **~22 Hz** and dispatches keys **while Qwen4 generates tokens**.
- **Live Themes, Reasoning & Ring-0 `:8080` API:** `set_theme` repaints `1280x800` in `<2 ms`; `/effort off|low|high|xhigh` switches visible `[THINK]` reasoning **without wiping KV cache**; pure-NASM Intel `e1000`/`e1000e` TCP/IPv4 serves an OpenAI HTTP/SSE API + editable Web UI on `:8080`.

</td>
</tr>
</table>

<table>
<tr>
<td align="center" width="50%">
<img src="assets/llm-asm-qwen4-cube3d.png" alt="Live 3D wireframe and golden inner cube hot-reloaded in Ring-0 by Qwen4