<div align="center">

# simbox

**Build once, compare mobile apps across Linux and a team Mac, and replay failures.**

[![CI](https://github.com/anshpay/simbox/actions/workflows/ci.yml/badge.svg)](https://github.com/anshpay/simbox/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/simbox?style=flat&color=2952ff)](https://pypi.org/project/simbox/)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-18181b?style=flat)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/license-MIT-2952ff?style=flat)](https://github.com/anshpay/simbox/blob/main/LICENSE)

[Install](#install) · [Quickstart](#quickstart) · [Commands](#everyday-commands) · [Documentation](#documentation) · [Projects](#declarative-execution-fabric-simboxtoml--simbox-fabric--simbox-up) · [Demos](#live-demos) · [Cloud](#one-click-cloud-deploy)

</div>

Describe your devices, build commands and routing rules in `simbox.toml`. Simbox runs each step on an eligible machine, verifies the app by SHA-256 and saves screenshots and differences in a portable trace. You can also run Android APK checks, export an offline HTML report or use a single Linux simulator.

The [Linux and Mac example](https://github.com/anshpay/simbox/blob/main/examples/linux-mac/README.md) builds an iOS Simulator app on a paired Mac, compares the same artifact on Linux and replays the comparison without rebuilding. Its loopback test uses fixture devices and a stand-in for Xcode. Live Mac validation is pending.

Simbox handles scheduling, device lifecycle and evidence. [x86sim](https://github.com/x86sim/x86sim) runs Apple simulators on x86_64 Linux. [reims-vgpu](https://github.com/steelbrain/reims-vgpu) and [QEMU](https://www.qemu.org/) power the macOS VM path. The Linux build tools use [xtool](https://github.com/xtool-org/xtool) and draw on [omarchy-apple-dev](https://github.com/joshuaswarren/omarchy-apple-dev).

> **Before you download simbox**
>
> Apple restricts Xcode and SDK use to Apple hardware running macOS and prohibits running macOS on non-Apple hosts. These limits apply even to local testing. Violations can put your app and your team's Apple Developer Program membership at risk, including app rejection or removal, certificate revocation and membership termination. [Read the risks and Apple terms](https://github.com/anshpay/simbox/blob/main/NOTICE.md#apple-licensing-risks).

## Install

Run the following from the root of your Simbox checkout with [uv](https://docs.astral.sh/uv/getting-started/installation/) and Python 3.12 or newer.

```bash
uv tool install .
```

## Quickstart

Run your first workflow in an empty directory. It needs no console, device, credentials or Apple downloads.

```bash
mkdir simbox-demo
cd simbox-demo
simbox fabric init
simbox fabric validate
simbox workflow list
simbox workflow run verify-pr
```

The generated `verify-pr` checks project references and expands the sweep into **48 planned cases**. It runs offline. Use `simbox verify` with an app and eligible devices for a live comparison. Existing projects with a `kind = "verify"` step still use that dedicated command.

| Next step | What you need |
| --- | --- |
| [Run iOS regression tests from a Linux controller](https://github.com/anshpay/simbox/blob/main/docs/building-apps.md#run-private-ios-qa-from-a-linux-controller) | A trusted console and a Mac worker with prebuilt XCTest products. |
| [Build once and replay on Linux and Mac](https://github.com/anshpay/simbox/blob/main/examples/linux-mac/README.md) | A self-hosted console, an opted-in Mac worker and a Linux runtime, or run the fixture test on one machine. |
| [Run a named test or visual sweep](#declarative-execution-fabric-simboxtoml--simbox-fabric--simbox-up) | A compatible test workspace or simulator app. Android verification and sweeps take APKs. |
| [Check one revision across six backends](https://github.com/anshpay/simbox/blob/main/examples/physical-ios/README.md) | Build SimboxProbe for each platform. The offline acceptance matrix flags missing live evidence. |
| [Choose a driver](https://github.com/anshpay/simbox/blob/main/docs/PARITY.md) | Check the operations and hardware each driver supports. Signing, archiving, releasing, Kotlin/Native linking and Xcode asset compilation require Apple hardware. |

The Tart driver manages VM lifecycle. The acceptance command needs a separate pinned guest session. Physical iPhone install and launch have mock coverage only. The Linux USB controller requires an existing pairing and a signed development export. It cannot capture phone screenshots. The native Mac driver lacks accessibility tree capture, and Linux x86sim lacks appearance, locale and Dynamic Type controls. Review driver support before selecting sweep axes.

## Optional Linux simulator setup

| | For simulators |
| --- | --- |
| Computer | 64-bit Intel or AMD running Linux. On ARM64 Linux, use a [macOS VM](https://github.com/anshpay/simbox/blob/main/docs/macos-vms.md) instead. |
| Graphics |