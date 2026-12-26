<p align="center">
  <img src="assets/idroid-logo.svg" alt="iDroid" width="96" height="96">
</p>

<h1 align="center">iDroid</h1>

<p align="center">
  Run unmodified iOS natively on Android, inside an ordinary app.<br>
  Or iPadOS, macOS, watchOS, tvOS.<br>
  No flashing. No root. No CPU emulation.
</p>

<p align="center">
  <a href="https://idroid.run/">Website</a> ·
  <a href="https://github.com/tiann/iDroid/releases/latest">Download APK</a> ·
  <a href="https://youtube.com/shorts/Af5EwiU-crM">Demo Video</a> ·
  <a href="KNOWN-ISSUES.md">Known Issues</a> ·
  <a href="https://github.com/tiann/iDroid/discussions">Discussions</a>
</p>

---

iDroid runs an unmodified iOS system on Android — up to the Home Screen and apps — natively
on your phone's arm64 CPU, inside an ordinary app, without root or flashing. There is no CPU
emulation and no hypervisor: a small program, `ikernel`, stands in for Apple's XNU kernel.
Apple's other systems are built on the same kernel, so iDroid runs them too: see
[Supported systems](#supported-systems).

> **Work in progress.** Expect rough edges and missing features. iDroid contains no Apple
> software: the app downloads the firmware directly from Apple's servers onto your device.

## Demo

<p align="center">
  <a href="https://youtube.com/shorts/Af5EwiU-crM">
    <img src="https://img.youtube.com/vi/Af5EwiU-crM/maxresdefault.jpg" alt="iOS 27.2 running on Android in an ordinary app" width="600">
  </a>
</p>

<p align="center">
  <a href="https://youtube.com/shorts/Af5EwiU-crM">Watch on YouTube Shorts: iOS 27.2 running on Android in an ordinary app</a>
  · Interactive preview at <a href="https://idroid.run/">idroid.run</a>
</p>

## Supported systems

| System | Device | Status | Download | Free storage |
| --- | --- | --- | --- | --- |
| **iOS 27.2.1** | iPhone 14 | Default, the most complete | 11 GB | 50 GB |
| **iPadOS 27.2.1** | iPad mini (6th generation) | Supported | 10.5 GB | 50 GB |
| **macOS 27.2.1** | MacBook Air (M1) | Experimental | 14 GB | 65 GB |
| **watchOS 27.2** | Apple Watch Series 9 | Experimental | 5 GB | 24 GB |
| **tvOS 27.3** ([guide](docs/tvos.md)) | Apple TV 4K | Experimental | 5 GB | 26 GB |
| **HomeView Software 27.3** ([guide](docs/homeview.md)) | Apple HomeView | Experimental | 7.4 GB | 29 GB |

Choose one on the welcome screen, and add others later in **Settings → Device**. The app
downloads and prepares each of them on the phone. They are installed side by side, each with
its own apps and data, and one runs at a time. In the experimental ones, some system services
and apps do not work yet.

## What it can do

This list is about iOS; the other systems share the kernel, the graphics and the network.

- **Ordinary app, no flashing or root.** Your Android system and data stay untouched.
  Switching away keeps iOS running in the background; force-stopping or uninstalling the app
  shuts it down cleanly.
- **Native speed.** iOS code runs directly on your phone's CPU with no instruction
  translation. After initial setup, iOS boots to the Home Screen in under a minute.
- **Hardware-accelerated graphics (up to 120 FPS).** Metal runs on your phone's GPU via
  Vulkan at up to your screen's refresh rate. Devices without a supported GPU are not
  supported; CPU rendering can be chosen there, and is slow.
- **Full-screen touch, gestures, keys, and sound.** Displays edge-to-edge around camera
  cutouts, supports iOS edge swipes (Home, Control Center) and Android volume keys, and
  plays iOS audio through your speaker.
- **Internet access.** iOS apps share your Android device's outbound network connection,
  while internal listening services stay confined to loopback.
- **Install `.ipa` apps.** Share an `.ipa` file to iDroid or open it with *"Install in
  iOS"* to install unencrypted builds onto the Home Screen. (App Store downloads are
  encrypted and will not run.) The same installer accepts IPA-format `.tipa` files.
  For downloads inside iOS, install **iDroid Assistant** in Android settings
  within iDroid, then share a file from Files to iDroid and confirm in iOS.
  This does not provide TrollStore privileges.
- **Browse an Android folder in Files (experimental).** Choose *Shared Android folder*
  in iDroid settings and grant read access to one folder. In the iOS assistant, tap
  *Connect or refresh Android folder*, then enable *iDroid* in *Files → Browse → … → Edit*.
  Update the assistant in iDroid settings after upgrading the bundled provider.
  Refresh from the assistant after changes. Stopping sharing blocks new reads but
  does not erase copies already downloaded to iOS.

## How it works

Android phones and Apple's devices share the arm64 architecture, so iDroid replaces only the
kernel. iOS is the example here; the other systems run the same way:

- **`ikernel` plays XNU.** Every system call iOS makes is intercepted via `seccomp` and
  answered by `ikernel` (BSD calls, Mach IPC, IOKit, and more).
- **Real processes.** Each iOS process runs as a Linux pro