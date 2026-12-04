# nvdriver

<img width="2172" height="724" alt="image" src="https://github.com/user-attachments/assets/a8c2c70c-a365-4ad2-a738-7e89e749555e" />

I am taking applications for co-maintainer, if you have been contributing and wish to help maintain this project, please reach out.  eric@quixi.ai

`nvdriver` (`nvidia_rs.ko`) is a clean-room, open-source `#![no_std]` Rust Linux kernel driver for NVIDIA GPUs. The goal is a full drop-in replacement for NVIDIA's proprietary kernel driver across core Linux hardware support, CUDA compute, 3D graphics (Vulkan/OpenGL), and Linux desktop video output (Wayland/X11/KMS), without the software restrictions NVIDIA ships in the closed driver.

It works with unmodified NVIDIA userspace (`libcuda.so`, `libnvidia-ml.so`, `nvidia-smi`, `NVENC`/`NVDEC`, PyTorch, cuDNN, NCCL, `llama.cpp`, Vulkan/OpenGL) and ships both standalone companion modules (`nvidia_rs_modeset.ko`, `nvidia_rs_drm.ko`, `nvidia_rs_peermem.ko`) and `CONFIG_MODVERSIONS` bridges for stock `nvidia-uvm.ko` and `nvidia-modeset.ko`/`nvidia-drm.ko`. One codebase covers pre-GSP GPUs (Maxwell, Pascal, Volta) alongside Turing, Ampere, Hopper, Ada Lovelace, Blackwell, and Rubin.

On Tesla V100 (`GV100`), `nvdriver` also supports opt-in HBM2 overclocking to 1107 MHz (V100S factory spec, +26.2% memory bandwidth, `1,041.7 GB/s` per card / `8.33 TB/s` across 8x V100) using `v100_hbm_ndiv=82`, along with dynamic P0 boost (`1290 MHz` default / `1425 MHz` configurable, `1380 MHz` XBAR, 1 Hz thermal guard) and live `nvidia-smi` / `hwmon` telemetry. The V100 HBM2 clock unlock builds on the hardware work of [arikamidotnet](https://github.com/arikamidotnet) and [FBR-ROM/FBR-RAM-Downloader](https://github.com/FBR-ROM/FBR-RAM-Downloader).

---

## Goals

- **Core Linux driver:** Native `#![no_std]` Rust bring-up for Maxwell through Blackwell and Rubin. Handles PCI/MMU/Pre-GSP and GSP-RM boot, `nvidia-smi`/NVML, `/sys/class/hwmon` sensors, clocks/power/thermals, NVENC/NVDEC, multi-GPU P2P/NVLink/RDMA, S3/RTD3 suspend, and both `x86_64` and `arm64`.
- **CUDA and compute:** Drop-in support for unmodified `libcuda.so`, UVM, PyTorch, cuDNN, NCCL, and `llama.cpp`, matching or beating the proprietary driver where hardware locks can be removed.
- **3D graphics (Vulkan and OpenGL):** Full hardware-accelerated rendering and compute with unmodified Vulkan and OpenGL stacks, including headless and PRIME render offload on datacenter and mining cards.
- **Linux desktop (video output):** Native display output for Wayland and X11 through `nvidia_rs_modeset.ko` and `nvidia_rs_drm.ko`: VBIOS DCB connector enumeration, KMS CRTC/plane/encoder pipelines, DP/HDMI/eDP link training, EDID, hotplug, and VRR/G-Sync on display-capable cards.

---

## What It Does Today

- **Unmodified userspace compatibility:** Runs stock `libcuda.so`, `libnvidia-ml.so`, `nvidia-smi`, `libnvidia-encode.so`, `libnvcuvid.so`, Vulkan/OpenGL userspace, PyTorch, cuDNN, NCCL, and `llama.cpp`, plus stock `nvidia-uvm.ko` and `nvidia-modeset.ko`/`nvidia-drm.ko` via version-aware bridges.
- **No artificial software locks:** Enables PCIe and Dynamic BAR1 P2P (`RMDynBar1P2PEnable=1` + `RMDisableFeatureDisablement=1`, plus optional PCIe P2P Atomics), Resizable BAR1 by default, native Linux `dma-buf` + `P2PDMA` / GPUDirect RDMA, unrestricted NVENC sessions and telemetry, full compute on mining cards (`CMP 100-210`, `170HX`, `90HX`, `70HX`, `50HX`, `40HX`, `30HX`, `P102-100`), opt-in SM Speed-Select FP32-accumulate Tensor unlock (`unlock_tensor_fp32_acc=1`), unprivileged hardware profiling (`unpriv_profiling=1` by default for non-root `ncu`/`nsys`/CUPTI), zero-reboot ECC toggle (`disable_ecc=1`), and vGPU/SR-IOV without CPUID or GRID licensing timers.
- **Opt-in HBM2/HBM2e and GDDR5X memory tuning:** Supports live runtime-writable HBM2 clock scaling on V100 (`v100_hbm_ndiv=82` for `1107 MHz` / +26.2% bandwidth, stock `877.5 MHz` by default for safety across all cards), multi-gen HBM2/HBM2e profiles for P100 and A100 (`p100_hbm_ndiv`, `ga100_hbm_ndiv`, verified with `tools/hbm_gate.py`), and Pascal GP102/GP104 GDDR5X timing profiles (`gddr5x_timing_profile`), with per-partition lock checks, automatic rollback on error, and clean restore on unload.
- **Native telemetry (`nvidia-smi` + `/sys/class/hwmon`):** Exposes per-GPU Linux `hwmon` sensors (`temp1_input`, `power1_average`, `in0_input`, `gpc_clock_mhz`, `mem_clock_mhz`, `gpu_util_pct`, `mem_util_pct` for `lm-sensors`, `btop`, `nvtop`, Prometheus `node_exporter`) alongside NVML/RMAPI telemetry (PROM BIT VBIOS version, `NV_PPWR_PMU_IDLE_COUNT` GPU/memory utilization, and PMGR I2C INA3221 power readings).
- **x86_64 and ARM64 PCIe (`ARCH=arm64`):** Builds for `x86_64-unknown-none` and `aarch64-unknown-none` (`-C target-feature=-neon,-fp-armv8`) with explicit non-coherent DMA cache sync (`dma_sync_single_for_cpu`/`device`) for ARM64 PCIe boards (RK3588, Ampere Altra, Apple Silicon Linux).
- **Pre-GSP and GSP-RM in one driver:** Drives Maxwell, Pas