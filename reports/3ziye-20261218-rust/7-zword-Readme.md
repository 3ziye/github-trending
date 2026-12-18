<p align="center">
  <img src="docs/assets/zword-banner.png" alt="Zword" width="560">
</p>

<p align="center">
  <strong>The reverse engineering engine built for AI agents.</strong><br>
  Decompile whole binaries in seconds. Every answer is backed by the original bytes.
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: Apache 2.0" src="https://img.shields.io/badge/license-Apache%202.0-blue"></a>
  <img alt="Written in Rust" src="https://img.shields.io/badge/written%20in-Rust-orange">
  <img alt="MCP server" src="https://img.shields.io/badge/MCP-native-black">
  <img alt="Platforms" src="https://img.shields.io/badge/platforms-Linux%20%7C%20macOS%20%7C%20Windows-lightgrey">
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#desktop-preview">Desktop preview</a> ·
  <a href="#use-it-from-your-agent">Agents</a> ·
  <a href="#use-it-from-the-terminal">Terminal</a> ·
  <a href="#what-it-reads">Formats</a> ·
  <a href="#benchmarks">Benchmarks</a> ·
  <a href="#documentation">Docs</a>
</p>

---

Zword reads executables, libraries, firmware and app packages. It finds their functions, follows every reference and decompiles machine code to clean, typed C. Point your agent at a binary and ask what it does. You get the function, its callers, its pseudocode and the evidence behind each answer, all in one call.

The engine ships with `zword` for the terminal and scripts, and `zword-mcp`, an MCP server that many agents can share at once. The optional [desktop preview](#desktop-preview) uses the same server.

## Why Zword

**⚡ Whole-binary speed.** Zword decompiles every function in a 12,000-function binary in under 7 seconds. Across five real-world binaries it turned 34,063 functions into pseudocode in 18 seconds, and not one failed.

**🧠 Built for agents from day one.** MCP is native here, not bolted on. Agents get one-call tools for find, decompile, callers, strings and diffs. Answers are compact and come back in pages, so even huge functions fit a model's context. Many agents can share one server, and an interrupted sweep picks up where it stopped.

**🔍 Answers you can trust.** Every answer says what was read directly from the file and what was inferred. Each function carries an explicit `complete` or `partial` status, and pseudocode cites the original instructions. On every gate run, more than 300 decompiled functions are recompiled and executed against the original binaries.

**📖 Pseudocode people actually read.** Measured function by function against Ghidra 12.2, Zword's output wins **64 to 18**, with 22 ties. It has 35% fewer `goto`s, 83% fewer unknown values and no `DAT_` placeholder names. It names imports, strings and globals, prints recovered struct definitions, and infers `void` returns.

**📦 Goes where the code lives.** Zword works inside IPSWs, kernelcaches, dyld shared caches, APKs, IPAs, disk images and console packages. It keeps each piece's original coordinates, so every answer points back to the exact bytes.

**🦀 Self-contained Rust.** No JVM, no Python and no project setup. Run it on Linux, macOS or Windows, on a laptop, in CI or in a container.

## Benchmarks

### Accuracy: highest DecBench Union score among traditional decompilers

<p align="center">
  <img src="docs/assets/zword-decbench.png" alt="DecBench Union scores with Zword 0.2.3 scored from C alone. Sample set — Zword 38.0%, Kuna 35.2%, angr 32.0%, IDA Pro 30.8%, Binary Ninja 28.0%, Ghidra 26.4%. Unoptimized — Zword 58.8%, Kuna 51.4%, IDA Pro 49.1%, angr 47.5%, Binary Ninja 37.9%, Ghidra 37.5%. Optimized — Zword 40.7%, Kuna 37.3%, IDA Pro 37.0%, angr 36.9%, Ghidra 31.5%, Binary Ninja 30.7%." width="900">
</p>

[DecBench](https://decbench.com) compares decompiled functions with their known source. It checks control flow, variable types against debug information, and whether the C recompiles to the same bytes. A function counts toward the **Union** score if it matches perfectly on at least one of those checks.

Zword 0.2.3 has the highest Union score on all three sets among the six traditional decompilers compared. That puts it ahead of IDA Pro, Binary Ninja, Ghidra, angr and Kuna. On unoptimized code, Zword scored **58.8%** against IDA Pro's 49.1% and Ghidra's 37.5%. Other entries, AI agents among them, score higher where DecBench ran them: up to 62.4% on the sample set and 72.1% on optimized code.

We compared Zword 0.2.2 and 0.2.3 using only their stored C output. Union scores rose from 37.2% to **38.0%** on the 250-function sample, from 58.2% to **58.8%** on 34,260 eligible unoptimized functions and from 40.0% to **40.7%** on 35,173 eligible optimized functions.

This is a local run, not an official leaderboard entry. It uses DecBench's scorer at the revision that gives the other tools' published results. Among the six tools, Zword leads on Union and GED in all three sets, and on Byte for optimized code; on Type, Kuna, angr and Binary Ninja still lead. See the [full tables and method](benchmarks/resu