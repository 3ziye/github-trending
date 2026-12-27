<div align="center">

# simbox

**Give your AI coding agent a safe, repeatable way to reproduce bugs, inject HTTP faults, diff SQLite/JSON/plist state, and run iOS, Android, and macOS from one CLI.**

[![CI](https://github.com/anshpay/simbox/actions/workflows/ci.yml/badge.svg)](https://github.com/anshpay/simbox/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/simbox?style=flat&color=2952ff)](https://pypi.org/project/simbox/)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-18181b?style=flat)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/license-MIT-2952ff?style=flat)](https://github.com/anshpay/simbox/blob/main/LICENSE)

</div>

## Give your agent this prompt to set up Simbox

The install commands below target v0.5.0 once its wheels are available on [PyPI](https://pypi.org/project/simbox/).

Using **Claude Code, Codex, Cursor, Windsurf, Gemini**, or any MCP-capable coding agent? Paste this prompt and let your agent set up Simbox for you:

```text
Set up Simbox v0.5.0 on my machine so you can use it to test and verify my code:

1. Check my OS, CPU architecture, libc and its version (on Linux), and whether `uv` and
   Python 3.12+ are installed.
2. Install Simbox with `uv tool install simbox==0.5.0` (run `uv tool update-shell`
   if needed). On Linux x86-64 or ARM64 (glibc 2.17+ or musl 1.1+) and macOS
   (Apple Silicon or Intel), the wheel includes the Python CLI, native Rust
   verification engine and MCP server. Other hosts get the Python CLI only.
3. Check whether `simbox help` lists native commands:
   - If native commands are available, register Simbox's stdio MCP server
     (`simbox mcp`) in my agent's MCP config (for Codex, run
     `codex mcp add simbox -- simbox mcp`), then confirm `simbox_discover` /
     `tools/list` exposes all 19 tools (`simbox_discover`, `world_snap`,
     `world_fork`, `fault_arm`, `clock_advance`, `fault_events`, `fault_replay`,
     `fault_stop`, `simbox_diff`, `simbox_verify`, `simbox_equiv`,
     `simbox_shrink`, `simbox_bisect`, `driver_route`, `driver_devices`,
     `driver_capture`, `driver_restore`, `driver_teardown`, and `driver_reconcile`).
   - Run an offline smoke test in a temporary folder: `simbox init-spec` and
     `simbox verify --spec example.simspec --world example.simspec.world --json`.
   - If the wheel is Python-only but `simbox-v2` is installed, register
     `simbox-v2 mcp` (Codex: `codex mcp add simbox -- simbox-v2 mcp`). Check
     the same 19 tools and run both smoke commands above with `simbox-v2`.
   - If only the Python CLI is available, run the offline workflow check
     in a temporary folder instead: `simbox fabric init` and
     `simbox workflow run verify-pr --json` (and note if I can build `simbox-v2`
     from source with Cargo for native MCP support).
4. Verify `simbox --version`, report what is ready, and ask what I want next:
   - Agent verification & MCP loop for my current repo
   - Linux Apple simulators (`simbox setup --dry-run`)
   - A macOS VM (`simbox doctor --profile macos26-x64`)
   - A paired team Mac or Android workflow (`simbox.toml`)
   - Cloud console deploy (follow deploy/AGENT_SETUP.md)

Guardrails: Do not spend money, expose public ports, print secrets in chat, or
download Xcode, Apple runtimes, or VM images without asking me first.
```

Simbox 0.3.0 introduced six Tier 1 tools to the native MCP server.
Use `driver_route` to check eligibility and `driver_devices` to get an exact identity.
`driver_capture`, `driver_restore` and `driver_teardown` act on that device.
`driver_reconcile` checks recovery after an interruption.
Android passed live lifecycle and state checks on v0.3.0. Live sign-off is pending for
`linux-x86sim` and `mac-native`. See [driver limits](https://github.com/anshpay/simbox/blob/main/docs/PARITY.md).

**Register MCP manually**

Use the following examples if the platform wheel provides `simbox mcp`. For a Python-only wheel with a separate native binary, use the `simbox-v2` examples below.

**For JSON-based MCP clients (Claude Code, Cursor, Windsurf, Gemini, etc.):**

```json
{
  "mcpServers": {
    "simbox": {
      "command": "simbox",
      "args": ["mcp"]
    }
  }
}
```

**For Claude Code**

```bash
claude mcp add simbox -- simbox mcp
```

If your MCP client lacks `~/.local/bin` on `PATH` (exit 127), use the absolute path printed by `command -v simbox` as the JSON `command` or after `--`. For example, run `claude mcp add simbox -- "$HOME/.local/bin/simbox" mcp`.

**For Codex CLI (uses TOML config):**

```bash
codex mcp add simbox -- simbox mcp
```

**Python-only wheel with a source-built or standalone binary**

Installing `simbox-v2` separately leaves the Python-only `simbox` command unchanged. Use the native executable for MCP. If your agent can't find it on `PATH`, replace `simbox-v2` with its absolute path.

```json
{
  "mcpServers": {
    "simbox": {
      "command": "simbox-v2",
      "args": ["mcp"]
    }
  }
}
```

For Codex, run