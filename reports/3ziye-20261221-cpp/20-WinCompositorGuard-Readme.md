<div align="center">

# WinCompositorGuard

**A standalone Windows 10/11 daemon that stops mouse stutter, sluggish typing, and slow Alt-Tab under heavy CPU and GPU load.**

<a href="https://www.patreon.com/loreanxavier"><img src="https://img.shields.io/badge/Support%20on%20Patreon-F96854?style=for-the-badge&logo=patreon&logoColor=white" alt="Support on Patreon"></a>

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Language](https://img.shields.io/badge/C%2B%2B20-Win32%20%2F%20NT%20%2F%20WDDM-2b2b2b?style=for-the-badge&logo=cplusplus&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-0-2ea043?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-2b2b2b?style=for-the-badge)

**[Why Windows stalls](#why-windows-stalls-under-load) · [Measured results](#measured-results) · [How it works](#how-it-works) · [Install](#install) · [Uninstall](#uninstall) · [Configuration](#configuration) · [Safety and limits](#safety-and-limits) · [Building](#building-from-source) · [AI Disclosure](#ai-disclosure) · [Support](#support)**

</div>

WinCompositorGuard supports Intel Core and AMD Ryzen processors, including models without hybrid cores or 3D V-Cache. When core isolation is enabled, it selects a core automatically using the topology reported by Windows.

> [!IMPORTANT]
> **WinCompositorGuard is made by one person in their spare time.** If it fixed your stutter and you want to support further work on it, please consider supporting on [**Patreon**](https://www.patreon.com/loreanxavier).

<p align="center">
  <img src="docs/benchmark.svg" alt="Measured DwmFlush refresh rate, frame spikes, and dwm.exe CPU saturation before and after running WinCompositorGuard" width="880">
</p>

## What it does

Under mixed load (a DX12 game, screen capture or streaming, a background build, CUDA/AI inference, or a sensor monitor), Windows can drop desktop composition, cursor motion, typing animations, and Alt-Tab down to 2-15 FPS even when the GPU still has headroom. Registry tweaks and Windows Settings do not fix it because the bottleneck sits in runtime thread scheduling, WDDM GPU queue priority, and Desktop Window Manager (`dwm.exe`) saturation.

`WinCompositorGuard.exe` is a single native C++20 binary (~0.6 MB, static build, zero external DLLs, no Windhawk, no kernel driver, no DLL injection). It runs in the system tray or headless in the background, keeps a dedicated physical performance core clear for `dwm.exe` and input handling, raises `dwm.exe` to WDDM `REALTIME` GPU scheduling, demotes runaway time-critical (`Priority 15`) threads that spin on a core, protects shell and global input hook processes from being pushed to `Idle`, and can reset a leaked `dwm.exe` cleanly if it collapses.

## Why Windows stalls under load

When we profiled a Ryzen 7 7800X3D + RTX 3090 system (2560x1440 at 240 Hz) experiencing 2-3 FPS mouse stutter, delayed keystrokes, and frozen Alt-Tab under load, three simultaneous timings separated the real cause from guesswork:

| Probe | Measured Value (Before) | Meaning |
| --- | --- | --- |
| `IDXGIOutput::WaitForVBlank()` | `4.20 ms` (`238.2 Hz`) | Physical scanout and display VBlank were fine. |
| `D3D11_QUERY_EVENT` GPU fence | `0.46 ms` median (`2.75 ms` max) | The GPU command processor was responsive. |
| `DwmFlush()` | `14.74 ms` avg (`67.8 Hz`, `30.36 ms` max) | DWM could not finish a desktop frame inside a 4.16 ms VBlank window. |

Reading live kernel thread counters through `NtQuerySystemInformation(SystemProcessInformation)` exposed four overlapping failures that standard Windows settings cannot address:

1. **No hardware Multi-Plane Overlays (`IDXGIOutput2::SupportsOverlays = False`).** On Ampere GPUs running 1440p at 240 Hz with DSC, MPO hardware planes are disabled in hardware. Every window, overlay, Alt-Tab preview, and software cursor fallback passes through `dwm.exe`'s single main composition thread (`CPartitionVerticalBlankScheduler`).
2. **DWM main thread saturation and multi-day leak.** After 5 days of uptime alongside Windows Graphics Capture (WGC) and `WDA_EXCLUDEFROMCAPTURE` windows, `dwm.exe`'s Priority 16 render thread was pinned at `93-100.8%` of a full 7800X3D core (`495 MB` private bytes, `80,103 MB` reported dedicated GPU memory counter).
3. **Runaway `Priority >= 15` background threads.** A sensor utility (`HWiNFO64.exe`, `TID 9700`) had a stuck `Priority 15` (TimeCritical) thread burning `100.0%` of a second physical core for 16+ hours. Because `Priority 15` outranks normal apps and input hooks, it starved the rest of the desktop whenever CPU utilization hit 100%.
4. **Priority inversion on global input hooks and shell hosts.** Any app using `SetWindowsHookExW(WH_KEYBOARD_LL)` or `WH_MOUSE_LL` (push-to-talk clients, hotkey managers, mouse tools) receives every keystroke and mouse packet synchronously from `win32kbase.sys` on a `Priority 8` thread. When `P