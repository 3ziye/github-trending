# MFlashKV

[![License: MIT](https://img.shields.io/badge/License-MIT-007EC6.svg)](LICENSE)
[![Paper: PDF](https://img.shields.io/badge/Paper-PDF-B45309.svg)](docs/MFlashKV-MiniMax.pdf)
[![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C.svg?logo=cplusplus&logoColor=white)](Makefile)
[![CUDA: SM90+](https://img.shields.io/badge/CUDA-SM90%2B-4C7100.svg?logo=nvidia&logoColor=76B900)](#build)
[![Ascend: 950 AIV](https://img.shields.io/badge/Ascend-950_AIV-CF0A2C.svg?logo=huawei&logoColor=white)](#ascend)
[![NVMe: 4 KiB](https://img.shields.io/badge/NVMe-4_KiB-6F42C1.svg)](API_IOLINK.md)

[Read the paper (PDF)](docs/MFlashKV-MiniMax.pdf)

MFlashKV lets accelerator kernels read and write 4 KiB blocks on an NVMe SSD. Each IoLink owns one NVMe I/O queue pair. Applications group requests by link and enqueue two stages on a native stream. The accelerator issues the first wave during submit and drains the batch during finish. The Linux target owns the controller and exports its queues, data slots and doorbells.

| Initiator | Data path | Public headers |
|---|---|---|
| [NVIDIA CUDA](#cuda) | A GPU warp drives a RoCEv2 RC queue pair through DOCA GPUNetIO. | [Batch descriptors](include/mflashkv/batch.hpp), [CUDA API](include/mflashkv/cuda.hpp) |
| [Ascend 950 AIV](#ascend) | An AIV drives a dedicated UDMA queue to segments exported by a local CPU URMA endpoint. | [Batch descriptors](include/mflashkv/batch.hpp), [Ascend API](include/mflashkv/ascend.hpp) |

The application owns payload memory and chooses the link for each request. Both backends accept the same descriptor array, device-side request counts and per-request status layout. Shared descriptors live in `mflashkv`. The `mflashkv::cuda` and `mflashkv::ascend` APIs supply connection setup and kernel launch on their native streams. [API and ownership](API_IOLINK.md) · [Transport design](DESIGN.md)

## SSD access while the target module is active

The `mflashkv_target.ko` kernel module runs on the SSD host. It takes exclusive control of the selected NVMe controller, creates I/O queues for the initiator and exposes its control interface at `/dev/mflashkv_target`. Before takeover, unmount filesystems, disable swap on the controller and stop I/O to all its namespaces. Once the native `nvme` driver is unbound, Linux loses block-device access to those namespaces and their filesystems.

**Taking over the controller preserves the data on the SSD.** Module startup and shutdown reinitialize the controller and its in-memory queues without formatting or erasing the media. After a read-only session, stop the target, unload the module and rebind the native driver. Linux can then rediscover the original partitions and mount any previously intact filesystems.

**A write overwrites the selected block.** The `write` example bypasses the filesystem and counts 4 KiB blocks from the start of namespace 1. A block can hold file contents, a partition table or filesystem metadata. Overwriting metadata can make the entire filesystem unmountable. Rebinding the driver cannot undo a write. Run the write example on a dedicated offline SSD whose contents you can overwrite. [Target configuration](target/README.md)

## Build

Run `make` to list the available targets. Each initiator target builds its library and both block I/O examples using its own SDK.

| Component | Requirements | Command |
|---|---|---|
| CUDA initiator | Linux x86-64, Hopper or newer GPU, RoCEv2 NIC supported by DOCA GPUNetIO verbs, C++17, CUDA Toolkit, DOCA 3.4, libibverbs and libmlx5 development files, and GPUDirect RDMA peer-memory support for GPU buffer registration | `make -j cuda DEPTH=256` |
| Ascend initiator | Linux AArch64, Ascend 950 AIV, UDMA, CANN with Bisheng, matching ACLSHMEM source and library, HCCP headers, libRA and liburma | `make -j ascend` |
| SSD target | Kernel build tree matching the running kernel, OFED for verbs or UBCORE for URMA | `make target TRANSPORT=verbs` or `make target TRANSPORT=urma` |
| CUDA HBM target | Verbs target requirements plus the CUDA Toolkit | `make target-hbm` |

## Examples

Run commands from the repository root. Each example uses controller index 0, queue ID 1, and a zero-based 4 KiB block number in namespace 1. Before loading either target, confirm that `getconf PAGESIZE` reports 4096 on the SSD host, verify `SSD_BDF` and `SSD_SERIAL`, then unbind the offline controller from its native driver and prevent automatic rebinding. Run `target_ctl` with `CAP_SYS_RAWIO` and access to `/dev/mflashkv_target`. Use a fresh, private directory for endpoint files, which contain access keys. [Target configuration](target/README.md)

### CUDA

The [read](examples/cuda/read.cc) and [write](examples/cuda/write.cc) examples each run a CUDA Graph against a remote verbs target.

1. On the initiator, build the examples. `ARCH` defaults to `sm_90`. The default architecture and `DEPTH=256` put `libmflashkv_cuda.a`, `read` and `write` in `build/cuda/sm_90/d256/`. A space-separated list builds nat