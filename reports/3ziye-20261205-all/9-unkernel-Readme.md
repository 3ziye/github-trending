<h1 align="center"><img alt="unkernel" src="assets/logo-wordmark.svg" width="400"></h1>

**A real Linux kernel, compiled to WebAssembly. It boots to a shell in less than a second.**

<p align="center">
  <a href="https://unkernel.dev/"><b>Try it</b></a> ·
  <a href="#-performance">Performance</a> ·
  <a href="#-a-real-kernel">Features</a> ·
  <a href="#-run-it-from-the-terminal">CLI</a> ·
  <a href="#-how-it-works">How it works</a> ·
  <a href="#-benchmarks">Benchmarks</a> ·
  <a href="#-use-it-from-javascript">JavaScript SDK</a>
</p>

unkernel is Linux 7.x built as a single wasm module with a real MMU. The
kernel (syscalls, scheduler, memory management, ext4, TCP/IP) is compiled
code, not emulated, so programs get Linux's own behavior down to the edge
cases. Only user programs are emulated: unmodified aarch64 (arm64) Linux
binaries, so Alpine and Debian packages run as they are.

[Open a page](#-try-it-in-the-browser) and you have a Linux machine with a
shell, a package manager, a persistent disk, internet access, and a screen
with sound. It runs entirely on your device, with nothing to install and no
server, and every layer is open source. [How it works](#-how-it-works)
explains the design.

<p align="center">
  <img alt="Linux programs run on kwemu, an aarch64 CPU linked into the Linux kernel, built together into unkernel.wasm, which talks to the JavaScript SDK" src="assets/architecture.svg" width="760">
</p>

## ⚡ Performance

Much of what makes a system feel slow lives in the kernel: starting
processes, syscalls, page faults, file and network I/O. In unkernel that
path runs at wasm speed.

- **Boot**: the kernel reaches `/init` about 70 ms after it starts, and the Alpine
  prompt appears 0.3 s after `node` launches. The page downloads about
  10 MB, and Alpine boots in 48 MiB of guest memory.
- **Syscalls at close to native cost**: `getppid` takes about 170 ns (110
  native, 1.7 µs under qemu-system), a 64-byte `read` about 170 ns (160
  native).
- **fork at native speed**: fork + exit + wait takes about 60 µs, against
  about 70 µs natively and 1.2 ms under qemu-system.
- **A JIT for user code**: hot aarch64 code, including the AES, PMULL and
  SHA instructions OpenSSL uses, is compiled to wasm while it runs. With
  it a shell loop runs 1.6 times and `sort` 2.3 times as fast as on the
  interpreter alone, and OpenSSL in the guest does AES-128-GCM at about
  100 MB/s and SHA-256 at about 160 MB/s.

The syscall and fork numbers were measured on 2026-11-14 (with the
riscv64 user space the project started with; the path through the kernel
is the same), the JIT numbers on 2026-11-18. CPU-heavy programs are well
behind native: `apk search` over the main index takes about 0.8 s, `apk
add python3` about 3.4 s. [Benchmarks](#-benchmarks) has the full numbers.

## 🐧 A real kernel

Anything a program relies on, from `/proc` and `epoll` to cgroups and
overlayfs, behaves as it does on a server, because it runs the same code.

- **A real MMU** (`arch/wasm` with Sv48 page tables): `fork`, `mmap`,
  copy-on-write, shared memory, threads and signals behave as they do on
  hardware. This is not a NOMMU port where programs are limited to `vfork`.
- **Linux's own file systems**: ext4, overlayfs, tmpfs, loop devices, FUSE,
  and 9p, which [mounts file systems](#mount-host-files) your program serves
  from the host. The root file system is an overlay: a read-only distro
  image under your changes, which go to a persistent ext4 disk, so
  everything you change survives a reload, and a safe mode recovers a
  system you broke.
- **Linux's own TCP/IP stack**, with DHCP and DNS, reaching the internet
  through your host's sockets or a Wisp proxy
  ([Add a network](#add-a-network)).
- **cgroups, namespaces, userfaultfd, fanotify and TUN**: enough for
  systemd to boot Ubuntu 26.10 to `multi-user.target`.
- **Devices**: a [framebuffer (`/dev/fb0`), evdev keyboard, mouse and touch,
  sound and a microphone through ALSA and `/dev/dsp`, a V4L2
  camera](#display-input-and-sound), [AF_VSOCK](#talk-over-vsock),
  [shared memory](#share-memory) with the host, a virtio-gpu with [guest
  GL](#gl-in-the-guest-browsers) and [Vulkan](#vulkan-in-the-guest-browsers-with-webgpu)
  on the page's WebGL2 and WebGPU, [VA-API video](#video-in-the-guest-browsers-with-webcodecs)
  on WebCodecs, and [serial ports](#serial-ports), [Bluetooth](#bluetooth)
  and [USB devices](#usb-devices) from Web Serial, Web Bluetooth and WebUSB.
- **aarch64 user space**: ARMv8.0-A with FP and AdvSIMD plus the AES,
  PMULL, SHA1, SHA2, SHA512, SHA3, CRC32 and LSE atomics extensions, so
  distribution binaries and
  OpenSSL's hardware AES, GHASH and SHA paths run unchanged. aarch64 is a
  first-class port of
  every distribution, so their full, current package archives are
  available.

[Known limits](#-known-limits) lists what is still missing.

## 🧰 What you can do with it

- **[Carry a Linux shell anywhere](#-try-it-in-the-browser).** Alpine Linux
  3.24 runs in Chro