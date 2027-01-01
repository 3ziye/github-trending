<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo/baku-dark.svg">
    <img alt="Baku" src="assets/logo/baku-light.svg" width="440">
  </picture>
</p>

Agents write [Psychoscript](https://github.com/anomalyco/psychoscript). Blender does the rest.

No add-on, no arbitrary Python: agents get a confined language, exact rollback and snapshots in a headless Blender that stays warm.

Runs on Linux x86_64, macOS Apple silicon, and Windows x64.

[Read-only session RPC](SESSION-WATCH.md): discover sessions, stream evaluated scene changes, and request previews locally or over paired iroh connections.

## Install

```sh
curl -fsSL https://anoma.ly/release/baku/cli/stable/install | sh
```

Windows x64 (PowerShell):

```powershell
irm https://anoma.ly/release/baku/cli/stable/install-ps1 | iex
```

In a sandbox where `~/.baku` isn't writable, run `ba` with `BAKU_RUNTIME_DIR=/tmp/baku`.

## Set up your agent

Paste this to your agent:

```text
Set up Baku, a headless Blender for agents
(https://github.com/anomalyco/baku):
1. Install it:
   Linux/macOS: curl -fsSL https://anoma.ly/release/baku/cli/stable/install | sh
   Windows (PowerShell): irm https://anoma.ly/release/baku/cli/stable/install-ps1 | iex
2. Add the skill: copy ~/.local/share/baku/current/skills/baku (Windows:
   %LOCALAPPDATA%\baku\current\skills\baku) into your
   skills folder. Check that "baku" is listed. If it's missing, refresh
   the skill list or ask the user to do so.
3. Connect it: use the ba CLI, or add the MCP server "baku" with
   the command: ba mcp --session film7-shot04
   Replace film7-shot04 with a unique name. Without --session or
   BAKU_SESSION, legacy clients share "default".
   For OpenCode, use this global mcp.servers.baku entry to share one
   process across folders, with independent Blender sessions:
   {"type":"local","command":["ba","mcp"],"cwd":"~","pool":true}
   Stateless MCP has no default session: create one with
   session_open({session:"film7-shot04",path}) or session_reset({}).
   A supplied name creates or replaces its scene. Omit it for a new id.
   An anonymous foreground reset expires after 10 minutes unused.
   Pass the id to Blender tools. Reconnect with session_list({}), never
   by reopening. Use absolute paths. Set a unique request_key on the
   original open/reset and reuse it on retries within 24 hours.
   For direct tools, --no-output-schema reduces catalog size; keep
   output schemas for code mode. schema_search and schema_describe
   take an optional session
   (any live one answers). ba session.list is the same local view from
   the CLI, for this runtime root. Save before a session ends, and
   close only your own with session_shutdown({session}).
4. Check it: ba --session setup session.ping,
   then ba --session setup session.shutdown
5. Learn it from the tool: ba guide, ba --help, ba describe <command>. Over MCP, use `ba_describe {topic}` for one guide section, e.g. `{"topic":"bpy to JS"}`.
```

## Editing and rendering

Each document has its own CPU-only Blender process. Opening, scripting,
saving and restoring scenes never reserve GPU capacity. You can keep editing
other documents while the card is busy. A job still owns its own session
until it finishes. Use `job.wait` or `job.cancel` with that session.

EEVEE, Workbench, GPU Cycles and GPU image bakes use isolated render workers.
The first GPU call starts one; the next can reuse its loaded scene, shaders
and persistent render data. `render.frame`, `render.sequence` and
`render.contact_sheet` use the same parameters as before. A Cycles CPU
render runs in the editor. `device: "CPU"` always bypasses GPU admission.
`bake.physics` and `bake.clear` modify the live scene and stay local.

`session.info.pid` identifies the editor. `gpu.enabled` reports whether
GPU rendering is allowed, not ownership of a GPU context. `gpu.worker_pid`
is null until a renderer is running. `gpu.vram_mib` is the renderer's
latest measured usage where the driver supports it. `session.ping` with
`init_gpu: true` explicitly warms the renderer. A failed renderer leaves
the editor and its undo history alive. Retry a failed render explicitly.

Two host policies are independent: `gpu_slots` (default 2 concurrent GPU
renders) and `max_gpu_sessions` (default 3 warm GPU processes). When a new
renderer needs capacity, the least recently used idle replica exits. The
author keeps the scene, snapshots, job history and preview files. Only
GPU work waits for a renderer. Under VRAM pressure an idle renderer can
also release render data without unloading its scene. A renderer is idle
between GPU calls even if its author is still computing inside a script.

`config.set` never starts a renderer. AUTO and CPU work without one.
To apply or persist a named GPU backend, warm the renderer first with
`session.ping` and `init_gpu: true`. `apply_engine: false` can store an
unverified backend only as a session preference.

Worker heartbeats cover slot waits an