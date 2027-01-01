# nvdriver-windows — The Official Unofficial NVIDIA Windows Driver

<p align="center">
  <a href="https://github.com/nvdriver/nvdriver-windows/releases/download/v0.3.0/nvdriver-windows-v0.3.0-win64.msi">
    <img src="https://img.shields.io/badge/Download_Windows_Installer-v0.3.0_(.msi)-76B900?style=for-the-badge&logo=windows&logoColor=white" alt="Download Windows Installer (.msi)" />
  </a>
  <a href="https://github.com/nvdriver/nvdriver-windows/releases/tag/v0.3.0">
    <img src="https://img.shields.io/badge/GitHub_Release-v0.3.0_Alpha-blue?style=for-the-badge&logo=github" alt="GitHub Release v0.3.0" />
  </a>
  <a href="https://github.com/nvdriver/nvdriver-windows/releases/download/v0.3.0/nvdriver-windows-v0.3.0-win64.zip">
    <img src="https://img.shields.io/badge/Portable_Zip-v0.3.0_(.zip)-555555?style=for-the-badge" alt="Download Portable Zip" />
  </a>
</p>

> **Direct Download (64-bit Windows 10 / 11):** **[`nvdriver-windows-v0.3.0-win64.msi`](https://github.com/nvdriver/nvdriver-windows/releases/download/v0.3.0/nvdriver-windows-v0.3.0-win64.msi)** · [All Release Assets & SHA-256 Checksums](https://github.com/nvdriver/nvdriver-windows/releases/tag/v0.3.0) · [Quick Install & Rollback Guide](#quick-install)

<img width="1376" height="768" alt="nvdriver-windows - The Official Unofficial NVIDIA Windows Driver" src="assets/hero.jpg" />

> **Platform:** This is the **Windows** driver repository. For Linux, see **[`nvdriver/nvdriver`](https://github.com/nvdriver/nvdriver)**.

**A 100% Rust (`#![no_std]`), clean-room, open-source NVIDIA WDDM kernel-mode driver (`nvdriver_wddm.sys`) for Windows — built on the architecture and hardware research of [`nvdriver/nvdriver`](https://github.com/nvdriver/nvdriver).**

## Mission

We are working toward two goals. **Neither is achieved yet.**

1. **Parity.** Our goal is that everything the stock NVIDIA driver can do on your card, this driver does, at the same speed: every feature stock enables, and every benchmark, measured against stock on the same machine. Until then, each gap in capability or performance is a tracked defect.
2. **Unlocks.** Our goal is to find where NVIDIA's driver holds your hardware back by policy rather than by physics (a feature switched off, a function restricted, performance capped), document exactly what is locked and how, and enable it. The card you bought should do everything its silicon can do. That includes overclocking: control of the performance settings (voltage, clocks, power and the rest) belongs to the user, beyond the ranges stock allows, with a safety shutdown kept in place to prevent hardware damage.

Parity comes first: an unlock is only worth having on a driver that already matches stock.

**Where we are today.** Not at parity: see the [paired benchmarks](#paired-benchmarks-nvdriver_wddmsys-vs-stock-nvidia-62147) for measured performance against stock and the [open issues](https://github.com/nvdriver/nvdriver-windows/issues) for missing capabilities. The restrictions targeted and lifted so far are listed in [docs/PARITY_AND_UNLOCKS.md](docs/PARITY_AND_UNLOCKS.md); that inventory is incomplete.

> **Project Status: Alpha Release ([`v0.3.0`](https://github.com/nvdriver/nvdriver-windows/releases/tag/v0.3.0), `20.0.16.2511`; `main` is at `20.0.16.2552`), installable (`.msi`), measured on one RTX 5090**
> `nvdriver_wddm.sys` is **installable today** via our standard Windows Installer (**`.msi`**) or PowerShell installer ([`tools/install_driver.ps1`](tools/install_driver.ps1)). It is measured on an NVIDIA GeForce RTX 5090 (`GB202`) in a KVM/VFIO guest, where it runs **D3D12 and D3D11 games and benchmarks** (Cyberpunk 2077 2.51, Black Myth: Wukong, 3DMark Steel Nomad and Solar Bay Extreme with DXR ray tracing, Togges, Untitled Goose Game, Wobbly Life) and DirectML inference, with the same Direct3D 12 feature tiers as stock (feature level 12_2, shader model 6.8, DXR 1.2).
>
> **Honest alpha caveats.** A capability sweep run on both drivers ([results](docs/capsweep/2026-12-23/DIFF.md), 2026-12-23) passes 92 checks on `nvdriver_wddm.sys` against 135 on stock. Not working:
> - **NVENC and NVDEC**: session creation fails with an error ([#164](https://github.com/nvdriver/nvdriver-windows/issues/164)).
> - **Vulkan** device creation ([#130](https://github.com/nvdriver/nvdriver-windows/issues/130)), **OpenGL** framebuffer objects ([#159](https://github.com/nvdriver/nvdriver-windows/issues/159)), hardware **video decode** through Direct3D ([#160](https://github.com/nvdriver/nvdriver-windows/issues/160), [#161](https://github.com/nvdriver/nvdriver-windows/issues/161)), **NVAPI** ([#158](https://github.com/nvdriver/nvdriver-windows/issues/158)) and **DLSS** ([#129](https://github.com/nvdriver/nvdriver-windows/issues/129)).
> - **Hardware-accelerated GPU scheduling** ([#153](https://github.com/nvdriver/nvdriver-windows/issues/153): completion by interrupt exists behind a trial switch, off by default; hardware queues are in progress) and **idle p