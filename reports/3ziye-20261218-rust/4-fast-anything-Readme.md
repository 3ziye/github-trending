<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/wordmark-gap-on-light.svg">
    <img src="docs/assets/wordmark-gap.svg" alt="Fast Anything" width="460">
  </picture>
</p>

<p align="center">
  <a href="https://trendshift.io/repositories/371252" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/371252/daily?language=Rust" alt="EL4CTEO/fast-anything: Rust repository of the day on Trendshift" width="250" height="55"></a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@el4cteo/fast-anything"><img src="https://img.shields.io/npm/v/@el4cteo/fast-anything?color=f74c00&label=npm" alt="npm"></a>
  <a href="https://crates.io/crates/fast-anything"><img src="https://img.shields.io/crates/v/fast-anything?color=f74c00" alt="crates.io"></a>
  <a href="https://github.com/EL4CTEO/fast-anything/actions/workflows/ci.yml"><img src="https://github.com/EL4CTEO/fast-anything/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/EL4CTEO/fast-anything/stargazers"><img src="https://img.shields.io/github/stars/EL4CTEO/fast-anything?color=f74c00" alt="GitHub stars"></a>
  <img src="https://img.shields.io/badge/Python%20%C2%B7%20Node%20%C2%B7%20TypeScript%20%C2%B7%20Ruby%20%C2%B7%20Java%20%C2%B7%20Kotlin%20%C2%B7%20Go%20%C2%B7%20PHP%20%C2%B7%20C%20%C2%B7%20C%2B%2B%20%C2%B7%20CUDA%20%C2%B7%20Swift%20%C2%B7%20C%23%20%C2%B7%20R%20%C2%B7%20PowerShell-2563eb" alt="Python, Node, TypeScript, Ruby, Java, Kotlin, Go, PHP, C, C++, CUDA, Swift, C#, R, PowerShell">
  <img src="https://img.shields.io/badge/Claude%20Code-plugin-d97757" alt="Claude Code plugin">
  <img src="https://img.shields.io/badge/MCP-server-555" alt="MCP server">
  <a href="#license"><img src="https://img.shields.io/badge/license-MIT%20%7C%20Apache--2.0-555" alt="MIT or Apache-2.0"></a>
</p>

# Fast Anything

Give Fast Anything the command that feels slow. It profiles the run, tests changes in a private copy and shows you the diff, the time saved and the memory cost.

You or your coding agent can optimize in the current language, explore a port or compare both on the same workload.

[CLI guide](docs/cli.md) · [AI agents](docs/agents.md) · [Languages](docs/languages.md) · [Benchmarks](docs/benchmarks.md) · [Coming from V1](docs/migrating-from-v1.md)

![Fast Anything running a two-file TypeScript optimization in Windows Terminal](docs/demo.gif)

In this demo, `--bundle` indexes allowed accounts in one TypeScript file and reuses a currency formatter in another. Fast Anything checks each function separately, then times the entire invoice report. The recording skips waiting time. The table below comes from a separate run.

## Install

```sh
npm i -g @el4cteo/fast-anything
fast-anything doctor
```

You need Node 24.14 or newer and Git. The package brings a prebuilt worker for Windows x64, Linux x64 and arm64, and macOS. `doctor` lists the runtimes and compilers it found.

Version 3 is a rewrite. If you used 1.x, read [what changed](docs/migrating-from-v1.md) before upgrading.

## Try the demo

The package includes a small TypeScript invoice report. Copy it somewhere you can write, then let Fast Anything find and test two fixes.

```sh
cp -r "$(npm root -g)/@el4cteo/fast-anything/examples/ts-invoices" invoices
fast-anything go --bundle --cwd invoices
fast-anything diff --cwd invoices
```

For the guided menu, run `fast-anything` in your project folder.

## Use your own project

Pick a command that finishes and produces repeatable output. Here’s how to find and investigate a bottleneck in a [TypeScript workspace](docs/typescript.md).

```sh
cd my-app
fast-anything inspect
fast-anything scan --workspace apps/report --script bench
fast-anything context
fast-anything plan --auto
```

Use `scan --quick` for a first look at a large JS, TS or Python project. `context` explains the leading cost, shows callers and suggests what to test. It reads the saved scan without running your code again.

| Option | What it does |
|---|---|
| `--native` | Keeps your current language |
| `--port` | Ranks alternatives using the measured code and available toolchains |
| `--auto` | Considers both paths |

Use `go` for built-in edits. For a custom change, run `prepare`, edit the returned copy and run `verify`. Review the `diff` before choosing `apply`. Use `undo` to restore the original files.

> Workloads and checks run with your permissions. Use trusted projects and disposable data.

## What counts as a win?

Fast Anything runs configured checks, compares outputs and measures peak memory. It interleaves the candidate with two sets of baseline runs to estimate timing noise. When the first timing is close, it measures more runs on its own before deciding. If the gain is still too uncertain, the result stays **inconclusive** and the patch cannot be applied.

Function profiling covers **15 languages**. Python, JavaScript and TypeScript also support call repl