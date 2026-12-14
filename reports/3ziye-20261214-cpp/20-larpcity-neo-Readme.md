# LarpCity Neo

LarpCity Neo is an experimental C++ compatibility layer for Windows. Both editions include the Direct3D 12 renderer, shader translator, launcher and configuration tools.

## Test 12

[**Download the Windows FULL packages**](https://github.com/larpcity/larpcity-neo/releases/tag/neo-t12) · [**Controls**](CONTROLS.md) · [**Features and settings**](FEATURES.md)

Choose the edition for your adapter. Check the ZIP against its matching SHA-256 file, then extract it into a new folder. Keep a backup of your settings and data. Open `LarpNeo.exe`, choose an input mode and select **Play**. Updated shader metadata can add preparation time on the first run.

| What changed | What to expect |
| --- | --- |
| NVIDIA memory | Cards with up to 8 GiB of dedicated memory use smaller buffer blocks. Tier 2 devices in this group share compact texture heaps. Neither setting lowers image quality. |
| NVIDIA shader compatibility | Adapters with a maximum wave size of 32 now use SDK-compatible metadata. The 64-lane compatibility path remains available. |
| AMD shader compatibility | Neo reads uniform pixel shader descriptor indices from the first active lane. On identified RDNA 2 adapters one compute shader keeps distinct indices for different lanes. |
| AMD preparation | When available Windows commit falls below 4 GiB, at most two workers start speculative pipelines. Other workers can still serve immediate requests. Normal preparation resumes at 6 GiB of headroom. |
| Both editions | Neo submits the final buffer comparison separately so preceding copies can finish their state transitions. The buffer allocator rechecks free space before keeping a new block. |

**Verification still needed.** Device removal, driver hangs and visual artifacts remain under investigation. If the problem returns, follow the [diagnostics guide](FEATURES.md#troubleshooting-and-private-diagnostics) and add the build, adapter, driver and steps to [the matching issue](https://github.com/larpcity/larpcity-neo/issues). Review reports for personal information before sharing.

Thanks to [iceboerg00 and the larp-amd contributors](https://github.com/iceboerg00/larp-amd) for the [pixel shader investigation](https://github.com/iceboerg00/larp-amd/commit/9fc9808c00c3ed28ab7eeccb53e10101b77e18b3) and [RDNA 2, preparation and queue-ordering work](https://github.com/iceboerg00/larp-amd/commit/3b762b79156dc5cef91aef785ef18b902bef998b). Neo adapts those findings to its C++ implementation. Thanks to everyone who shared crash reports and comparison runs.

## Development after Test 12

The changes below are on `main`. The Test 12 downloads above are unchanged.

| Area | Change | Contributors |
| --- | --- | --- |
| Command recording | Claim list state and resource records per operation. Readers and competing recorders wait for exclusive access. | [leixner](https://github.com/leixner) [#385](https://github.com/larpcity/larpcity-neo/pull/385) |
| Memory reports | Count refusals separately for the streaming budget and arena space, and calculate per-minute rates only for timed reports. | [starmrgamer123-hub](https://github.com/starmrgamer123-hub) [#402](https://github.com/larpcity/larpcity-neo/pull/402) |
| Startup timing | Measure pipeline startup across midnight and UTC offsets, and flag unusable timestamps as unknown. | [starmrgamer123-hub](https://github.com/starmrgamer123-hub) [#404](https://github.com/larpcity/larpcity-neo/pull/404) |
| GPU diagnostics | Report device loss, removal codes, diagnostic availability and subsequent pipeline errors. | [starmrgamer123-hub](https://github.com/starmrgamer123-hub) [#403](https://github.com/larpcity/larpcity-neo/pull/403) |
| Build diagnostics | Read current build names and identify adapters when DXGI and Windows report different vendors. | [starmrgamer123-hub](https://github.com/starmrgamer123-hub) [#406](https://github.com/larpcity/larpcity-neo/pull/406) |
| Capture comparison | Compare render targets by frame and pass, locate the first difference above a threshold and flag unusual pixel patterns. | [starmrgamer123-hub](https://github.com/starmrgamer123-hub) [#409](https://github.com/larpcity/larpcity-neo/pull/409) |
| Command validation | Check copy regions, depth and stencil clears, indirect arguments and query destinations before recording. | [starmrgamer123-hub](https://github.com/starmrgamer123-hub) [#408](https://github.com/larpcity/larpcity-neo/pull/408) |
| Sampler compatibility | Check sampler settings and use point mip selection with anisotropic filtering on supported devices. | [starmrgamer123-hub](https://github.com/starmrgamer123-hub) [#410](https://github.com/larpcity/larpcity-neo/pull/410) |
| GPU timing | Show per-queue gaps in benchmark reports with separate window medians and frame-weighted averages. | [starmrgamer123-hub](https://github.com/starmrgamer123-hub) [#405](https://github.com/larpcity/larpcity-neo/pull/405) |
| Descriptor staging | Let readers share cached views and avoid updating the range