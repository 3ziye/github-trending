# LineageOS 24.0 for x86_64 PCs

Device tree for `lineage_pc_x86_64`: LineageOS (Android 17) on ordinary PCs, installed into a folder on
an existing partition and booted through GRUB, in the spirit of Android-x86 and BlissOS.

## Download

- ISOs: [SourceForge](https://sourceforge.net/projects/capivaos/files/android-17/) or the faster
  [Google Drive mirror](https://drive.google.com/drive/folders/1AagGNpQH3B95SoMwQtx95HVGm5BQeh1N?usp=drive_link).
- Installed systems update themselves from the **System updates** app.

## Status

| Part | State |
|---|---|
| Product, board, lunch | builds (`system.img`, live ISO) |
| Kernel | upstream 7.2 with Fedora's config + Android requirements, built with AOSP clang |
| Graphics | Mesa (radeonsi, iris, crocus, r600, nouveau, virgl, svga, llvmpipe, softpipe, zink; RADV, ANV, NVK, venus), minigbm on Mesa's GBM, drm_hwcomposer; virgl checked in QEMU/KVM (`virtio-vga-gl`); VMware and VirtualBox need their SVGA with 3D acceleration on (VirtualBox: VMSVGA) |
| Boot | `pc-init` initrd (folder install, live ISO); the live ISO boots to the desktop in QEMU/KVM; UEFI Secure Boot through shim + MOK checked in QEMU (shim, GRUB, signed kernel) |
| HALs | AOSP software HALs, AIDL audio over ALSA, Wi-Fi (nl80211), Bluetooth with the profiles of a PC, USB cameras, IIO sensors (accelerometer, gyroscope, magnetometer, rotation vector, light), our Power HAL. They start in QEMU; real hardware is tested one PC at a time, see [Tested devices](#tested-devices) |
| Installer | `PcInstaller` app + `pc-installd` root service ([packages/apps/PcInstaller](https://github.com/mateusseiboth/android_packages_apps_PcInstaller)), UEFI and BIOS, install, update (also from a USB drive on an installed system) and removal; GRUB's BIOS boot sector checked in QEMU, Android not yet booted |
| Desktop UI | [vendor/pc/ui](https://github.com/mateusseiboth/android_vendor_pc_ui) + `pc` branches of frameworks/base and Launcher3; runs in QEMU/KVM (screenshots below) |
| Linux terminal | **Terminal** runs Linux containers (Debian, Ubuntu, Fedora, Arch...) through the root service `pc-containerd`, with an Android shell; Linux apps open as windows through PcWayland |
| ARM apps | arm64 through libndk_translation (Berberis), 32-bit ARM through Intel Houdini 14, both from a local-only vendor folder |
| Google services | microG by default; a Google apps edition for builders who bring the files themselves |
| Browser | Chromium "Android Desktop" (Google's snapshot builds, fetched by the builder, signed with our key); Jelly when the fetch or the key is missing |
| Screen reader and voice | microG edition: BackTalk (`fyi.quin.backtalk`) and eSpeak NG (`com.reecedunn.espeak`), fetched by the builder; Google apps edition: TalkBack and Google's voice |
| Remote desktop | CapivaRDP ([rdp-client-android](https://github.com/mateusseiboth/rdp-client-android), `br.com.capivapp.rdpclient`), the owner's signed APK from the local `vendor/capivapp` (never pushed), in both editions; builds without it lack the app |
| Surface | linux-surface kernel patches, touch screen and pen (iptsd), sensors, Type Cover keyboard, Pro 7 microphones |
| Updates | **System updates** applies one-file updates and patches to an installed system ([docs/UPDATES.md](docs/UPDATES.md)) |
| Boot log | `pc-bootlog`: the live log as a terminal instead of the boot animation; runs in QEMU/KVM. Logs of the last boots and kernel panics are kept in the install folder |
| Power | our Power HAL (`power/`): profiles, boosts and ADPF hint sessions, device power saving on battery, charge limit, turbo, idle states, power limits (PL1/PL2), fan speed (curves, modes); touchpads and wired network cards do not wake the PC; lid and power button behaviors |

## Sources

Sync LineageOS 24.0 with the projects of LineageOS for PCs on top. They are listed in
[`local_manifest.xml`](local_manifest.xml), the same file the ISOs are built from:

```sh
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
mkdir -p .repo/local_manifests
curl -o .repo/local_manifests/pc.xml https://raw.githubusercontent.com/mateusseiboth/android_device_pc_x86_64/lineage-24.0/local_manifest.xml
repo sync
device/pc/pc_x86_64/patches/apply.sh
```

`patches/apply.sh` applies the few fixes this tree carries for projects it does not fork
(`patches/<project path>/*.patch`, with `git am`, so the original author stays); run it again after every
`repo sync`, it skips what a project already has. Today: Mesa's BLORP fix for Sandy Bridge and older
Intel graphics from Mesa 26.1.2 (garbled text and images on Mesa 26.1,
[mesa#15435](https://gitlab.freedesktop.org/mesa/mesa/-/issues/15435)), a Bluetooth stack fix that
lets old controllers without Low Energy (Bluetooth 2.1/3.0, such as the Atheros AR3011) turn on with
Classic only, instead of crashing the Bluetooth process in a loop, Mesa svga's RGBA and RGBX window
buffers for VMware, a fix to the default Bluetooth HAL, which spun on short rfkill reads at 