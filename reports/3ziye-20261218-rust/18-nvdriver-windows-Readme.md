# nvdriver-windows — The Official Unofficial NVIDIA Windows Driver

<p align="center">
  <a href="https://github.com/nvdriver/nvdriver-windows/releases/download/v0.2.0/nvdriver-windows-v0.2.0-win64.msi">
    <img src="https://img.shields.io/badge/Download_Windows_Installer-v0.2.0_(.msi)-76B900?style=for-the-badge&logo=windows&logoColor=white" alt="Download Windows Installer (.msi)" />
  </a>
  <a href="https://github.com/nvdriver/nvdriver-windows/releases/tag/v0.2.0">
    <img src="https://img.shields.io/badge/GitHub_Release-v0.2.0_Alpha-blue?style=for-the-badge&logo=github" alt="GitHub Release v0.2.0" />
  </a>
  <a href="https://github.com/nvdriver/nvdriver-windows/releases/download/v0.2.0/nvdriver-windows-v0.2.0-win64.zip">
    <img src="https://img.shields.io/badge/Portable_Zip-v0.2.0_(.zip)-555555?style=for-the-badge" alt="Download Portable Zip" />
  </a>
</p>

> **Direct Download (64-bit Windows 10 / 11):** **[`nvdriver-windows-v0.2.0-win64.msi`](https://github.com/nvdriver/nvdriver-windows/releases/download/v0.2.0/nvdriver-windows-v0.2.0-win64.msi)** · [All Release Assets & SHA-256 Checksums](https://github.com/nvdriver/nvdriver-windows/releases/tag/v0.2.0) · [Quick Install & Rollback Guide](#quick-install)

<img width="1376" height="768" alt="nvdriver-windows - The Official Unofficial NVIDIA Windows Driver" src="assets/hero.jpg" />

> **Platform:** This is the **Windows** driver repository. For Linux, see **[`nvdriver/nvdriver`](https://github.com/nvdriver/nvdriver)**.

**A 100% Rust (`#![no_std]`), clean-room, open-source NVIDIA WDDM 3.3 kernel-mode driver (`nvdriver_wddm.sys`) for Windows — built on the architecture and hardware research of [`nvdriver/nvdriver`](https://github.com/nvdriver/nvdriver).**

> **Project Status: Alpha Release ([`v0.2.0`](https://github.com/nvdriver/nvdriver-windows/releases/tag/v0.2.0) · WDDM 3.3 `20.0.16.2171`) — Installable (`.msi`) & Live-Verified on RTX 5090**
> `nvdriver_wddm.sys` is **installable today** via our standard Windows Installer (**`.msi`**) or PowerShell installer ([`tools/install_driver.ps1`](tools/install_driver.ps1)) and is **live-verified on an NVIDIA GeForce RTX 5090 (`GB202`)** running CUDA 13.5 (`llama.cpp`), ONNX Runtime CUDA/cuDNN 9, DirectML/Windows ML (D3D12), Vulkan 1.4, OpenGL 4.6, hardware NVDEC (H.264/HEVC/AV1), **unlocked concurrent NVENC (10/10 sessions)**, and full `nvidia-smi` telemetry (`0 ERR!`).
>
> **Honest alpha caveats:** Full 3D gaming (D3D12 depth/stencil `ZCull`), bare-metal HDMI/DP monitor scanout, and non-`GB202` live Windows silicon bring-up are still in active development — see [Known Limitations](#known-limitations) below.

---

## Quick Install

### Option A — Windows Installer (`.msi`) (Recommended · No WDK Required)

1. Enable Windows Test-Signing (required for pre-WHQL alpha builds; requires Secure Boot disabled in UEFI) and reboot once:
   ```powershell
   bcdedit /set testsigning on
   ```
2. Download and double-click **`nvdriver-windows-v0.2.0-win64.msi`** from [GitHub Releases](https://github.com/nvdriver/nvdriver-windows/releases).
   The Windows Installer wizard trusts `nvdriver_wddm_test.cer`, installs `nvdriver_wddm.inf` via `pnputil`, wires your local Windows DriverStore NVIDIA UMD paths (without redistributing any proprietary binaries), and registers in **Windows Settings → Apps**.

To roll back cleanly to the stock NVIDIA driver at any time, simply uninstall **`nvdriver-windows`** from **Windows Settings → Apps** (or run `msiexec /x nvdriver-windows-v0.2.0-win64.msi`).

### Option B — Portable Zip & PowerShell Installer

1. Download and extract **`nvdriver-windows-v0.2.0-win64.zip`** from [GitHub Releases](https://github.com/nvdriver/nvdriver-windows/releases).
2. Open **PowerShell as Administrator** in the extracted folder and run:
   ```powershell
   .\install_driver.ps1
   ```
   To roll back: `.\install_driver.ps1 -Uninstall`

### Option C — Build & Install from Source

Requires Rust (`x86_64-pc-windows-msvc`), LLVM/LLD, and Windows WDK `10.0.26100.0` (see [docs/INSTALL.md](docs/INSTALL.md)):

```powershell
git clone https://github.com/nvdriver/nvdriver-windows.git
cd nvdriver-windows
.\tools\install_driver.ps1 -BuildFromSource
```

In a disposable Windows test VM, the source installer stages local UMD data in a private temporary directory. When the installed NVIDIA driver uses separate NVAPI loaders, the local package includes the matching signed 32-bit and 64-bit implementations from the same DriverStore directory. Keep this package on that machine. The default `tools/package_driver.ps1` build excludes those files.

After validating the SYS, run `tools/test_package_driver.ps1` to check staging and clean restaging with WDK Inf2Cat. This test does not install a driver.

---

## Live Verified RTX 5090 Workloads & Benchmarks

Measured live on **Windows 11 x64 (KVM/VFIO passthrough)** with **GeForce RTX 5090 (`GB202`, 32 GiB GDDR7)** running pure-Rust `nvdriver_wddm.sys` (`v20.0.16.2167`–`v20.0.16.2171`):