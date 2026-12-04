# VIctory xmem

[VIctory](https://github.com/Marvisak/VIctory) on Linux with an AMD card.
A patched RADV maps the title's memory straight into the GPU, the way the
console shares it, so nothing is copied back and forth every frame.

This repository contains source code only. Use only a lawfully obtained copy of
the game; the project does not help obtain it and does not support unlawfully
obtained copies.

**Status:** VIctory xmem is maintained. A rewrite is being developed in a
separate private repository.

## Quick start

```sh
./setup.sh
./run.sh shaders
./run.sh play
```

- The first run asks for your game folder and writes `run.conf`. You can instead
  set `GAME=/path/to/your/dump` in it.
- The first `play` opens the game once to learn its pipelines: it presses
  Enter by itself, closes, prepares them all and opens again. Leave it alone
  until then: several minutes and roughly 8 GiB of cache (empirical). If
  interrupted, run `play` again to resume.
- With `VICTORY_WARM=0`, the game opens at once and builds pipelines at first
  use: missing geometry and stutter at first, improving as the cache fills.

## Requirements

Linux and an AMD GPU. `setup.sh` names missing tools and Mesas dependencies.
The full tool and `pkg-config` lists are in [docs/BUILD.md](docs/BUILD.md).

`wine` is required when Proton is not used. Proton is auto-detected unless
`USE_SYSTEM_WINE=1`; `PROTON=` overrides the detection.

## Build and update

`setup.sh` fetches and builds Mesa, vkd3d-proton, a patched Wine server (unless
Proton is used), the Windows SDK and VIctory itself. `./setup.sh fsr4` is the
optional FSR 4 step. `build.sh` builds the Windows target; `update.sh` merges
the latest `origin/main` and rebuilds. Before merging, it backs up the title's
saves and settings to `saves-backup/` in this checkout, keeping the newest 10
per data directory.

See [docs/BUILD.md](docs/BUILD.md) for versions, required packages and the
single-step rebuild commands.

## Running

| Command | Effect |
|---|---|
| `./run.sh shaders` | Translates every shader in `shaders.rpf` into the shader cache |
| `./run.sh warm` | Prepares pipelines |
| `./run.sh play` | Runs the game, preparing pipelines first unless `VICTORY_WARM=0` |

The launcher warns when GPU-accessible memory (GTT) is below 10240 MiB.
`KEEP_FREE` leaves 8192 MiB of RAM to the system by default, or 2048 MiB on
hosts with 18 GiB or less. Below 12288 MiB available for the game, it may swap
and stutter. A `systemd-inhibit sleep:idle` lock is held while the game runs.

### 16 GB of RAM

The title allocates a fixed amount of memory at start: about 12 GB on Series X
and 7.8 GB on Series S, the same on every preset. Here it is pinned RAM unless
it is paged to the card, so presets lower detail and card memory but not this.
It fits in 16 GB, but tightly:

- Raise the GPU's memory limit: `amdgpu.gttsize=11264 ttm.pages_limit=3145728`
  on the kernel command line (the launcher warns below 10240 MiB).
- Close what you can. Browsers and launchers come out of the same RAM.
- **Series S is the more stable choice**: it fits with room to spare. It uses
  the title's own upscaler and 1920x1080 output by default. Larger outputs stop
  it while it starts, and render scales above 2/3 once gameplay starts.
- **Series X needs `VICTORY_TILE_HEAP_MB=3977`.** Its streaming heap is
  6236 MiB against Series S's 3977 MiB, and the title fills it once the world
  loads. With Series S's size Series X fits, but it is still tighter and slower
  than Series S, and it may stream more than the smaller heap holds. It is the
  only profile with FSR 4 output and frame generation.
- Frame generation and ray tracing add to memory use: turn them off first when
  it is too tight.

## Configuration

Put settings in `run.conf`, or after the mode:

```sh
./run.sh play VICTORY_PRESET=medium
```

> **`VICTORY_*` variables set before `./run.sh` are cleared.** Put them after the
> mode instead.

Precedence, from lowest to highest:

1. Preset files
2. `run.conf`
3. `NAME=value` arguments after the mode

`F1` opens the in-game menu. It is on by default; `VICTORY_MENU=0` disables it.
In it, `F10` saves and restarts the game.
The menu edits `run.conf` directly, keeps comments and unknown lines, and saves
at once. Changes apply at the next start, except `VICTORY_PANEL`, which applies
immediately. Choosing a preset writes its name and clears explicit overrides
for the settings it owns; preset values are not copied into the file. An
existing `local/menu.conf` is migrated once, with a backup at
`local/run.conf.before-menu`.

> Settings without an explicit choices list only cycle `0|1` in the menu,
> including numeric ones. Edit `run.conf` for other values.

### Common settings

| Setting | Default | Effect |
|---|---|---|
| `CONSOLE` | `series-x` | `series-x` or `series-s` |
| `VICTORY_PRESET` | unset | `potato`, `low`, `medium`, `high`, `ultra` |
| `VICTORY_OUTPUT` | `2560x1440` | Output size; with FSR 4, 3840x2160 unless set; Series S: 19