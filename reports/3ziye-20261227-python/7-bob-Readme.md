<h1>
<picture>
<source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.svg">
<img src="docs/logo.svg" alt="Bob" width="230">
</picture>
</h1>

**A 3D modeling, lighting and rendering engine for AI agents.** One small file, no dependencies.

> **Bob is built for AI agents.** You tell your agent what you want; it writes a short Bob script,
> reads the checks Bob sends back, fixes its own mistakes and hands you the model, picture or video.
> To edit by hand, open Bob's files in Blender or any 3D tool.

**[Download the latest release](https://github.com/bndrwe/bob/releases/latest)** or [install in one
line](#how-to-use-it). If you want to support future work on Bob,
[buy me a coffee](https://buymeacoffee.com/bndrw88). Setup and capability questions: [FAQ](docs/FAQ.md).

- **Small:** one static binary of 1,273,785 bytes, no dependencies.
- **Fast:** on Bob's 31-part benchmark set, up to 564x faster than Blender (258x on average) and
  up to 2.9x faster than Sculta 0.5.1 (1.9x on average) ([numbers and limits](#benchmarks)). Long scripts
  stay fast: a plate with 160 cuts, one after another, builds in about 0.05 s.
- **Photoreal:** a CPU path tracer with HDRI and physical skies, real metals, glass, subsurface
  scattering, photo textures, depth of field and lens effects. One line, `photo()`, puts the subject
  in a room with window light and a camera lens.
- **Or fast:** ask your agent to "render fast" and Bob draws the picture instead of ray tracing it (`--fast`), for
  drafts, quick looks and long videos.
- **Fur, weather and buildings:** `fur()` grows hair, grass or plush on any part, `snow()`, `rain()`,
  `fog()` and `wind()` fill the air, and
  `mat("windows")` puts lit rooms behind the glass of a whole street of houses.
- **Moving characters:** skeletons, walk cycles, hair and straps that swing, and GLB files with
  named clips for game engines.
- **Made for agents:** the core language fits on one screen (`bob spec`, about 1,200 tokens), the
  rest comes a name at a time (`bob spec gear`), and every part comes back with compact checks an agent can read (closed solid, holes, volume, size,
  parts that almost touch), so it can see and fix its own mistakes. Errors give the line, the
  column and the fix, and `--preview` checks a scene without a full render. Through MCP a
  script is sent once and after that only its changes. Batch runs build many models or variants in one call: 20 variants
  of one part cost less than half the tokens per model of 20 calls with the whole script ([bench/tokens.py](bench/tokens.py)). Works from the shell or as an
  [MCP server](tools/mcp/README.md).

![Bob against Sculta and Blender](bench/results/figures/summary.png)

## How to use it

You don't need to learn Bob. Your agent does.

**1. Install it.** Paste this to your coding agent (Claude Code, Codex, Cursor, or any agent with a
shell):

```
Install Bob from github.com/bndrwe/bob by running its installer: tools/install.sh on Linux or
macOS, tools/install.ps1 in PowerShell on Windows. Then run `bob spec` to learn the language.
```

It runs on Linux and in cloud agents, on Windows and on macOS, as one small program each. Using Claude Desktop, Cursor
or another MCP app? The installer also sets up Bob's [MCP server](tools/mcp/README.md) and prints
the line to add.

**2. Ask for what you want, in plain words.**

> A white ceramic coffee mug on a walnut table, soft morning light from a window. Render it at
> 1080p and give me a GLB I can open in Blender.

> A wall bracket for a 25 mm pipe with two screw holes, as an STL I can 3D print.

> A 5 second camera orbit around a brass desk lamp, as a looping GIF.

**3. Your agent builds it with Bob.** It writes a few lines of Bob script and runs it. Bob builds
each part, usually in milliseconds, and reports back on each one: is it a closed solid, how many pieces,
how many holes, its volume and size, and whether two parts almost touch without being joined.
That last one catches mistakes a person would only notice in the picture:

```
warning: parts "mug" and "handle" almost touch (gap 0.0055); join them with add() or move one
- mug: F=98 WT=ok vol=0.167 bbox=[-0.4,-0.4,0]..[0.4,0.4,1]
- handle: F=290 WT=ok vol=0.005 bbox=[0.41,-0.05,0.2]..[0.64,0.05,0.8]
```

The agent reads that, attaches the handle, and runs it again:

```
- mug: F=400 WT=ok g=1 vol=0.172 bbox=[-0.4,-0.4,0]..[0.62,0.4,1]
```

One solid part with one hole through it (`g=1`, the handle loop). Then Bob renders the scene.

**4. Get your files.** Pictures as PNG, animations as GIF or video, and models as GLB, STL, OBJ,
3MF, STEP or USDZ for Blender, a 3D printer, CAD, a game engine, an iPhone or a web page.

**See it live.** `bob-live scene.pipe` opens the scene in a live window on Windows, Linux and macOS
and updates it on every save;
`--lan` shows it on your phone too ([live preview](tools/live/README.md)).
`bob-live scene.pipe --page scene.html` writes the view as one file you can send to anyone; it opens
in any b