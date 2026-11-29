# Xbox2Windows

**[Join the Xbox2Windows Dev Discord](https://discord.gg/DMcmNtpd6R)** · [Project status](#current-results-and-open-work) · [Get involved](#community-and-contributions) · [Build on Windows](#first-build) · [Choose an experiment](#choose-an-experiment) · [Coverage chart](#instruction-coverage) · [Run the GPU check](#run-the-gpu-check)

Xbox2Windows researches static recompilation from Xbox Series X|S (Scarlett) to x64 Windows. It translates selected x64 machine code into C++ and selected gfx1013 shaders into desktop DXIL. You can run the public tests without a game installation.

> **Startup.** On an RTX 4060 Laptop, a modified diagnostic EXE with automatic assertion continuation played the intro, displayed readable setup text and reached loading. Startup of the original EXE, main-menu navigation and gameplay remain unverified. [Progress and current blockers #870](https://github.com/R0Y00/Xbox2Windows/issues/870) · [RX 9070 XT report](https://github.com/R0Y00/Xbox2Windows/pull/1135) · [GPU tasks #874](https://github.com/R0Y00/Xbox2Windows/issues/874)
>
> **Static recompilation.** A source-built EXE reads two compressed BC7 texture pages and draws them. Native Windows, mapped PE and AOT builds produced identical pixels on RTX 4060 Laptop and WARP. [Archive-to-draw test #1331](https://github.com/R0Y00/Xbox2Windows/pull/1331)
>
> **Shader compilation.** The full-package scan found a DXIL compilation route for 26,500 of 26,503 shader records.

## Community and contributions

- **Follow the project or ask a question.** Start in `#start-here` on Discord. Read `#announcements` for verified progress or ask in `#general`. Everyone is welcome to follow along. For a build problem that others may hit, post the commit, command and error in [Development Q&A](https://github.com/R0Y00/Xbox2Windows/discussions/categories/development-q-a).
- **Test your GPU without building.** Run the [standalone Windows GPU check](#run-the-gpu-check) and post the generated report in [issue #1](https://github.com/R0Y00/Xbox2Windows/issues/1). Failures and capability skips are welcome.
- **Contribute code or review a change.** Pick a [good first issue](https://github.com/R0Y00/Xbox2Windows/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) or a [task tagged help wanted](https://github.com/R0Y00/Xbox2Windows/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22). Check existing claims and [open PRs](https://github.com/R0Y00/Xbox2Windows/pulls), then say what you plan to test on the issue. The [contribution guide](CONTRIBUTING.md) covers patches, reproducible reports and reviews.

Use `#dev-coordination` on Discord to find a reviewer and `#windows-testing` to arrange a test run. Record claims, test evidence, review conclusions and decisions on the corresponding GitHub issue or PR. Keep game files, dumps, distribution links and private logs local.

[New contributor guide](https://github.com/R0Y00/Xbox2Windows/discussions/75) · [Report a bug or propose research](https://github.com/R0Y00/Xbox2Windows/issues/new/choose) · [Code of conduct](CODE_OF_CONDUCT.md) · [Private security reports](SECURITY.md)

## Current results and open work

| What runs | What was compared |
|---|---|
| **x64 programs from PE entry** | A two-record archive reader runs with blast 1.3 decompression under Windows, the PE mapper and the recompiled build. The three agree on output bytes, callback order, completed records, allocations, releases and exit status, including truncation and a refused output window. [Reproduce the archive comparison](docs/experiments.md#recompiling-the-blast-decoder) |
| **Raster draw from PE entry** | The shim-startup EXE reuses one D3D12 texture across three 64×64 draws, including a partial compute update and a pipeline change. Native, mapped and recompiled runs match all 16,384 RGBA bytes per frame. A skipped update is detected at the first stale pixel. A second fixture uploads an 8x8 RGBA8 and a mode-6 BC7 texture from the CPU and samples them through a vertex-buffer quad, byte-exact across the three runners, with half-texel-UV and corrupted-upload negative controls. [Reproduce the draw comparison](docs/experiments.md#exe-startup-through-the-desktop-runtime-shims) |
| **Two shadow submissions from PE entry** | A source-built EXE creates its device through the Xbox shim, chooses each shadow-map slot, and submits and waits for each frame through the fixture provider. Native, mapped and AOT runs compare both color and depth frames. A rejected second submission preserves the first frame and releases the four tracked surfaces and device. [Run the two-frame comparison](docs/experiments.md#two-shadow-frames-from-the-exe-entry) |
| **Pixel shaders** | At `c849f7a`, 851 of 12,101 PS records compiled, built D3D12 pipelines and matched controlled output on RTX 4060 Laptop and WARP. A two-mip draw verifies explicit LOD 0. A separate probe follows a constant-buffer read shared by 529 blocked records. Swapping buffers changes all 1,