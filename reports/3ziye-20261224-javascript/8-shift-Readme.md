<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/images/logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/images/logo-light.svg" />
    <img src="assets/images/logo-light.svg" alt="Shift" height="48" />
  </picture>
</p>

<p align="center">
  <strong>Shift · One bug, competing patches, independent tests.</strong><br />
  An open-source coding agent harness for Claude Code, Codex, your terminal or a local workspace.
</p>

<p align="center">
  <a href="https://github.com/chen9965/shift/releases/tag/v0.4.0"><img src="https://img.shields.io/badge/release-v0.4.0-365ABA?style=flat-square" alt="Release v0.4.0" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-1F2937?style=flat-square" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/platforms-macOS%20%7C%20Linux%20%7C%20Windows-4B5563?style=flat-square" alt="macOS | Linux | Windows" />
  <a href="#benchmarks"><img src="https://img.shields.io/badge/HARD--51%20%281017%29-48%2F51%20historical-16A34A?style=flat-square" alt="Historical Flash 1017 run · HARD-51 48/51" /></a>
</p>

<p align="center">
  <strong><a href="https://github.com/chen9965/shift/releases/download/v0.4.0/Shift-Setup-0.4.0-x64.exe">Download for Windows x64</a></strong> · <a href="https://github.com/chen9965/shift/releases/tag/v0.4.0">v0.4.0 release</a> · <a href="#mcp-and-skills">CLI / MCP</a><br />
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="#quickstart">Quickstart</a> · <a href="#architecture">Architecture</a> · <a href="#skill-market">Skill Market</a> · <a href="#benchmarks">Benchmarks</a>
</p>

**A cache setting of zero turns into 60 seconds after restart.** Two patches pass the usual cases. One uses `ttl || 60`, the other `ttl ?? 60`. A test written from the contract alone separates them: an explicit zero must stay zero.

[Fast Arena](src/server/team-plan.ts) gives one model three parallel jobs after scouting. Two workers approach the fix independently. A third designs checks from the requirements without seeing either patch. A judge compares diffs and test evidence. The cache example is illustrative. See the [task ledger](experiments/swebench-pro/README.md#task-ledger) for recorded cases.

**Historical benchmark** · DeepSeek V4.1 Flash **1017** resolved **48/51** tasks on SWE-bench Pro V2 HARD-51. Each attempt averaged **$0.38 in OpenCode Go allowance** or **$0.64 at the API list prices used then**. This subset has not been rerun on v0.4.0. [Inspect the ledger and costs](#benchmarks).

**v0.4.0** · [Resume an interrupted Arena run](#resume-arena) · [Inspect candidate checks](src/server/team-arena.ts) · [Read the scheduler](src/server/teams.ts)

![Reviewing a parallel run in Shift](assets/images/ui-diff.png)

---

## Quickstart

**Windows x64** — [Install Shift](https://github.com/chen9965/shift/releases/download/v0.4.0/Shift-Setup-0.4.0-x64.exe), connect a model in Settings and check its name in the composer. Model calls use your provider’s quota.

| What you need | How to start |
| --- | --- |
| Ask a question or make a focused edit | Choose **Chat**. Add a folder only when you need local files. Questions need no repository. |
| Split a goal across agents | Choose **Parallel**, describe the goal and send. **Auto** handles the assignments. In an existing chat, use **+** to start parallel work or type `/swarm`. |
| Compare patches for the same bug | Choose **Parallel → Team Setup**. **Arena Fast** compares two candidates. **Arena** compares three and adds cross-checks. |

**For Arena edits**, select the original [Git repository root](src/server/git.ts) on a branch with at least one commit and a clean working tree. Check for pending changes with `git status --short`. Each candidate edits a separate worktree. Review the diffs and test records before applying a patch. Choose **Plan** for read-only analysis.

**CLI and Web** require Node.js 24+. On the web, use a signed-in native client or set a provider environment variable before starting Shift and enter its name in Settings.

<a id="mcp-and-skills"></a>
### 1. Skill, MCP or CLI

Choose the command you need below. `arena` and `mcp` share `mcp-runtime` by default. Only one process can use a data directory at a time. Wait for the CLI to finish or quit the MCP client that started Shift. To run both, append `--data-dir` with a different absolute path to each command.

```bash
# Install portable skills from the repository. For the v0.4.0 bundle, use setup below instead.
npx skills add chen9965/shift

# Register MCP for this project (macOS, Linux or WSL). For native Windows use the JSON below.
claude mcp add shift -- npx -y https://github.com/chen9965/shift/releases/download/v0.4.0/shift-run-cli-0.4.0.tgz mcp

# Install the bundled v0.4.0 skills. This overwrites matching skill files.
npx -y https://github.com/chen9965/shift/releases/download/v0.4.0/shift-run-cli-0.4.0.tgz setup --install-skills

# Ru