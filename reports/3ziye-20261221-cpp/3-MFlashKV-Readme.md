# MFlashKV

[![License: MIT](https://img.shields.io/badge/License-MIT-007EC6.svg)](LICENSE)
[![Paper: PDF](https://img.shields.io/badge/Paper-PDF-B45309.svg)](docs/MFlashKV-MiniMax.pdf)
[![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C.svg?logo=cplusplus&logoColor=white)](Makefile)
[![CUDA: SM80+](https://img.shields.io/badge/CUDA-SM80%2B-4C7100.svg?logo=nvidia&logoColor=76B900)](#build)
[![AMD HIP](https://img.shields.io/badge/AMD-HIP-ED1C24.svg?logo=amd&logoColor=white)](#hip)
[![MUSA: mp_31](https://img.shields.io/badge/MUSA-mp__31-6741A5.svg)](#musa)
[![Ascend: 950 AIV](https://img.shields.io/badge/Ascend-950_AIV-CF0A2C.svg?logo=huawei&logoColor=white)](#ascend)
[![NVMe: 4 KiB](https://img.shields.io/badge/NVMe-4_KiB-6F42C1.svg)](API_IOLINK.md)

[Read the paper (PDF)](docs/MFlashKV-MiniMax.pdf)

MFlashKV lets accelerator kernels read and write 4 KiB blocks on an NVMe SSD. Each IoLink owns one NVMe I/O queue pair. Applications group requests by link and enqueue two stages on a native stream. The accelerator issues the first wave during submit and drains the batch during finish. The Linux target owns the controller and exports its queues, data slots and doorbells.

| Initiator | Data path | Public headers |
|---|---|---|
| [NVIDIA CUDA](#cuda) | CUDA kernels drive local NVMe queues directly or use DOCA GPUNetIO for RoCEv2. | [Batch descriptors](include/mflashkv/batch.hpp), [CUDA API](include/mflashkv/cuda.hpp) |
| [AMD HIP](#hip) | HIP kernels drive RoCEv2 RC queue pairs through [ROCm XIO](https://github.com/ROCm/rocm-xio). | [Batch descriptors](include/mflashkv/batch.hpp), [HIP API](include/mflashkv/hip.hpp) |
| [Moore Threads MUSA](#musa) | A GPU kernel drives an mlx5 RoCEv2 RC queue pair directly. | [Batch descriptors](include/mflashkv/batch.hpp), [MUSA API](include/mflashkv/musa.hpp) |
| [Ascend 950 AIV](#ascend) | An AIV drives a dedicated UDMA queue to segments exported by a local CPU URMA endpoint. | [Batch descriptors](include/mflashkv/batch.hpp), [Ascend API](include/mflashkv/ascend.hpp) |

The application owns payload memory and chooses the link for each request. Every backend accepts the same descriptor array, device-side request counts and per-request status layout. Shared descriptors live in `mflashkv`. The `mflashkv::cuda`, `mflashkv::hip`, `mflashkv::musa` and `mflashkv::ascend` APIs supply connection setup and kernel launch on their native streams. [API and ownership](API_IOLINK.md) · [Transport design](DESIGN.md)

## 🔥 News

- **[2026/12/15]** Added [Moore Threads MUSA support](#musa) for GPU-initiated NVMe reads and writes over RoCEv2.
- **[2026/12/15]** Added [AMD HIP support](#hip) for GPU-initiated NVMe reads and writes over RoCEv2 via [ROCm XIO](https://github.com/ROCm/rocm-xio).
- **[2026/12/14]** Released [PureLRU](#cuda-purelru), a standalone, high-performance LRU cache manager for GPUs.
- **[2026/12/10]** Added [GPU-initiated local NVMe I/O](#local-ssd) for NVIDIA GPUs without an RDMA NIC.
- **[2026/12/06]** Open-sourced MFlashKV with support for [NVIDIA CUDA over RoCEv2](#cuda) and [Ascend AIV over UDMA](#ascend).

## SSD access while the target module is active

The `mflashkv_target.ko` kernel module runs on the SSD host. It takes exclusive control of the selected NVMe controller, creates I/O queues for the initiator and exposes its control interface at `/dev/mflashkv_target`. By default, the target accepts NVMe controllers from any vendor. Use [`vendor_ids`](target/README.md#shared-controller-parameters) to restrict the allowed vendors. Before takeover, unmount filesystems, disable swap on the controller and stop I/O to all its namespaces. Once the native `nvme` driver is unbound, Linux loses block-device access to those namespaces and their filesystems.

**Taking over the controller preserves the data on the SSD.** Module startup and shutdown reinitialize the controller and its in-memory queues without formatting or erasing the media. After a read-only session, stop the target, unload the module and rebind the native driver. Linux can then rediscover the original partitions and mount any previously intact filesystems.

**A write overwrites the selected block.** The `write` example bypasses the filesystem and counts 4 KiB blocks from the start of namespace 1. A block can hold file contents, a partition table or filesystem metadata. Overwriting metadata can make the entire filesystem unmountable. Rebinding the driver cannot undo a write. Run the write example on a dedicated offline SSD whose contents you can overwrite. [Target configuration](target/README.md)

## Build

Run `make` to list the available targets. Each initiator target builds its library and both block I/O examples using its own SDK.

| Component | Requirements | Command |
|---|---|---|
| [CUDA PureLRU](#cuda-purelru) | C++17, CUDA Toolkit 12.2 or later, Hopper or newer GPU | `make -j lru-cuda` |
| CUDA local | Linux x86-64, Ampere or newer GPU, C++17, CUDA Toolkit 12.2 or later, GPU access to the SSD doorb