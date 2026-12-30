<p align="center"><img src="assets/icon.svg" width="88" height="88" alt="Oronix"></p>

<div align="center">

# Oronix

Run unmodified Linux CLI and GUI apps (Wayland & rootless X11) on non-rooted Android without Termux, `proot`/`ptrace`, or a VM.

English | [简体中文](README_zh.md) | [Releases](https://github.com/Era-Nova/oronix/releases) | [Docs](#documentation) | [Demo Video (Bilibili)](https://www.bilibili.com/video/BV1chSxzQER3)

`Android 10+ (arm64-v8a)` · `~1.4 MB Gradle-free APK` · `No bundled GPU drivers` · `GPL-3.0 / Commercial`

</div>

<p align="center">
  <a href="https://www.bilibili.com/video/BV1chSxzQER3">
    <img src="https://oronix-cdn.honkai.today/oronix/oronix_wps_dnd_840px_10fps.gif" width="760" alt="Launch desktop WPS Office from Oronix and drag images from Android Gallery">
  </a>
  <br>
  <sub>Launch desktop WPS Office directly from Oronix, split-screen as a native Android window, and drag &amp; drop images from Android Gallery · <a href="https://www.bilibili.com/video/BV1chSxzQER3"><b>▶ Watch the full 4-min demo on Bilibili →</b></a></sub>
</p>

---

## Why Oronix?

- **Fast in-process runtime (`janux`)**: Selective `seccomp-bpf` + `SIGSYS` runs hot syscalls natively without `proot` or a VM, with `bwrap` and OverlayFS.
- **Native Wayland & rootless X11**: Each app is an Android window, with external display projection, Graphics Tablet Mode, pluggable external Linux Desktop WMs (`oronix-wm-v1`), and `scrcpy --new-display` virtual-display support.
- **Optional GPU acceleration (Adreno & experimental Mali)**: Dual-side Turnip (Qualcomm Adreno) and experimental `PanVK-kbase` / System Vulkan Mode 2A (Mali v6–v14, e.g. MediaTek Dimensity & Xiaomi XRing O1) for Vulkan 1.4 & Zink OpenGL 4.6 over zero-copy `dmabuf` — drivers come from the packages channel and are matched to the device's GPU, with a shared Global Default or per-instance Guest driver, every listed version, local `.so`/`.zip` import, and automatic CPU fallback elsewhere.
- **Multi-instance Nix, managed bases, portable backup & zero-compile Store**: Shared `/nix`, isolated glibc roots (`Desktop` & lightweight `CLI` managed bases from the Nix-signed `oronix-channel-packages` channel), hot-updatable app compat rules, one-tap portable JSON backup/share & SAF/URL sync, `--max-jobs 0`, mirrors, and 1-click built-in + custom presets (Starter, CLI, Dev, Creative, Vulkan AI, Box64+Wine).
- **Full desktop integration**: Low-latency PulseAudio ↔ AAudio (playback + opt-in mic), soft-keyboard & customizable shortcuts, key remapping, optional zero-network KeyBridge & UsbBridge (`/dev/bus/usb` OTG passthrough with live `NETLINK_KOBJECT_UEVENT` hotplug for `libusb`/`fastboot`/`dfu-util`/`openocd`, opt-in SDL HID `libusb` passthrough for DualSense/Switch Pro, 1-tap notification **Disconnect USB** kill-switch, plus live hot-plug `/mnt/usb` removable USB storage mapping) companion APKs, rumble gamepads, native file dialogs + Android Files, offline `xterm.js`, and Android 12+ guardrails.
- **Tiny ~1.4 MB Gradle-free APK**: Pure Java 11 and C, zero AndroidX, and zero bundled third-party GPU drivers.

### Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://oronix-cdn.honkai.today/oronix/01_store_en.png" width="100%" alt="Oronix Nix Package Store"><br>
      <sub><b>Nix Package Store</b> · 135k+ packages, curated catalog &amp; zero-compile binary caches</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://oronix-cdn.honkai.today/oronix/02_tablet_mode_4k.jpg" width="100%" alt="External 4K display and Graphics Tablet Mode"><br>
      <sub><b>External Display &amp; Tablet Mode</b> · 4K Rnote with stylus pressure over USB-C</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://oronix-cdn.honkai.today/oronix/03_gpu_180fps_osu.jpg" width="100%" alt="osu! running at 180 FPS via Turnip dmabuf"><br>
      <sub><b>Hardware GPU Acceleration</b> · <code>osu!</code> at 180 FPS via Turnip + zero-copy <code>dmabuf</code></sub>
    </td>
    <td width="50%" align="center">
      <img src="https://oronix-cdn.honkai.today/oronix/04_vkmark_fastfetch.png" width="100%" alt="fastfetch and vkmark 19412 on Adreno 830"><br>
      <sub><b>Native Wayland &amp; Vulkan</b> · <code>fastfetch</code> &amp; <code>vkmark</code> (19,412) on Adreno 830</sub>
    </td>
  </tr>
</table>

---

## How It Compares

| | **Oronix** | **TAWC** | **`nix-on-droid`** | **Termux + `proot-distro`** | **Android Linux Terminal (AVF)** |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Mechanism** | `seccomp-bpf` + `SIGSYS` (`janux`, userspace `exec`) | `seccomp-bpf` + `SIGSYS` (`tawcroot`, kernel re-exec) | Termux + `proot` (`ptrace`) | Native Bionic + `proot` | Debian VM on pKVM |
| **Syscall / I/O** | Native hot path; 6–30× vs `proot` | Native hot path; slower `exec`/paths vs `janux` | `ptrace` path/exec overhead | Zero overhead native; `proot` slow | Native guest; VM RAM/boot |
| **GUI & GPU** | Built-in Way