# nvdriver

<img width="2172" height="724" alt="nvdriver" src="https://github.com/user-attachments/assets/a8c2c70c-a365-4ad2-a738-7e89e749555e" />

> **Platform:** This is the **Linux** driver repository. For Windows, see **[`nvdriver/nvdriver-windows`](https://github.com/nvdriver/nvdriver-windows)**.<br>
> **Website:** [nvdriver.io](https://nvdriver.io)

I am taking applications for co-maintainer, if you have been contributing and wish to help maintain this project, please reach out.  eric@quixi.ai

**nvdriver** is a clean-room, open-source Linux kernel driver for NVIDIA GPUs, written in `#![no_std]` Rust. It
builds `nvidia_rs.ko`, a drop-in replacement for NVIDIA's proprietary kernel driver that runs the **unmodified NVIDIA
userspace**: `libcuda.so`, `nvidia-smi`/NVML, NVENC/NVDEC, Vulkan/OpenGL, PyTorch, cuDNN, NCCL and `llama.cpp`.

**Contents:** [What is it about?](#what-is-it-about) · [What works today](#what-works-today) ·
[Build for your GPU](#build-nvdriver-for-your-gpu) · [How to contribute](#how-to-contribute) ·
[Documentation](#documentation) · [Credits](#credits)

---

## What is it about?

- **One open driver from Maxwell to Rubin.** Maxwell, Pascal and Volta are driven natively in Rust (pre-GSP);
  Turing through Blackwell and Rubin boot NVIDIA's GSP-RM firmware. The Rust core links into a thin Linux C shim; the
  kernel does not need `CONFIG_RUST`.
- **Exact behaviour of the stock driver.** Every RM control, UVM ioctl, page-table format and firmware protocol is
  derived from the released driver (`580.178.04`, plus driver profiles for `615.71.09` and later) and checked
  against it offline (unit tests, binary oracles, QEMU guests). Silicon checks cover the families the
  [matrix](docs/GPU_SUPPORT_MATRIX.md) marks as verified; Hopper, Blackwell 1 and Rubin are verified offline only so
  far. The rules for this are in [AGENTS.md](AGENTS.md) §1.
- **No artificial software locks.** P2P and Dynamic BAR1 on GeForce, unlimited NVENC sessions, ECC toggle without a
  reboot, unprivileged profiling, full compute on mining cards, clock and memory tuning. Full list:
  [docs/FEATURES.md](docs/FEATURES.md).
- **CUDA, 3D and the Linux desktop.** Compute and UVM, Vulkan/OpenGL, and display output for Wayland/X11 through
  `nvidia_rs_modeset.ko` and `nvidia_rs_drm.ko`, or the stock display modules through a bridge.

---

## What works today

| GPU family | Path | Status ([details](docs/PARITY_AND_UNLOCKS.md)) |
|---|---|---|
| **Volta** (GV100: Tesla V100, Quadro GV100, Titan V) | pre-GSP, native | Tesla V100: live silicon verified against stock (0-diff), head-to-head numbers in [PERFORMANCE.md](docs/PERFORMANCE.md); Quadro GV100 verified on silicon; Titan V not yet tested on silicon |
| **Ada Lovelace** (AD102–AD107: RTX 4060–4090, L4, L40) | GSP-RM | Live silicon verified on RTX 4060; Stage 2 desktop, video and HDMI audio on RTX 4060 |
| **Ampere** (GA100, GA102–GA107) | GSP-RM | Community-verified on silicon (RTX A4500, RTX 3080 Ti desktop) |
| **Turing** (TU102–TU117) | GSP-RM | Community-verified on silicon (RTX 2060, GTX 1650; RTX 2070 on stacked integration branches, not bare `master`) |
| **Blackwell 2** (GB202–GB207: RTX 50, RTX PRO Blackwell) | GSP-RM | Partial hardware coverage |
| **Pascal** (GP100–GP108) | pre-GSP, native | Partial hardware coverage |
| **Maxwell 1 / 2** (GM107/GM108, GM200–GM206) | pre-GSP, native | Partial hardware bring-up |
| **Hopper, Blackwell 1, Rubin** | GSP-RM | Wired and verified offline; no silicon yet |
| **Tegra** (Jetson AGX Xavier) | SoC | Offline HALs; silicon bring-up pending |

- **Per GPU and per feature** (core, CUDA, graphics, display): [docs/GPU_SUPPORT_MATRIX.md](docs/GPU_SUPPORT_MATRIX.md)
- **Performance vs. the proprietary driver:** [docs/PERFORMANCE.md](docs/PERFORMANCE.md)
- **Reports from real installs:** [docs/FIELD_REPORTS.md](docs/FIELD_REPORTS.md)
- **Not a daily desktop driver yet:** display output works on some Ampere and Ada cards, not on Pascal
- **What is still missing:** [docs/KNOWN_LIMITATIONS.md](docs/KNOWN_LIMITATIONS.md) and [docs/MILESTONES.md](docs/MILESTONES.md)

> [!WARNING]
> This is a kernel driver under active development. A failed bring-up can hang the machine or leave the GPU
> unusable until a power cycle. Test new hardware in a disposable VFIO VM first
> ([docs/GPU_BRINGUP_GUIDE.md](docs/GPU_BRINGUP_GUIDE.md)).

---

## Build nvdriver for your GPU

The step-by-step guide per distribution (Ubuntu/Debian, Arch/CachyOS, Fedora, NixOS, Secure Boot, upgrades,
rollback) is [docs/INSTALL.md](docs/INSTALL.md). This section shows which pieces your GPU needs.

### 1. Prerequisites

- Linux `x86_64` or `arm64` with the kernel headers (`/lib/modules/$(uname -r)/build`)
- Rust via `rustup` (the repository pins the toolchain and the `x86_64-unknown-none` target; on ARM64 run
  `rustup target add aarch64-unknown-none`)
- The NVIDIA userspace of the driver release you run (`libcuda.so`, `nvidia-smi`, ...)

### 2. What your GPU needs

| Your 