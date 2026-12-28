<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/readme-header-dark.png">
    <img alt="Physika by Voyager" src="docs/images/readme-header-light.png" width="600">
  </picture>
</p>

<p align="center">
  <a href="https://pypi.org/project/physika/"><img alt="PyPI" src="https://img.shields.io/pypi/v/physika?label=PyPI&color=black"></a>
  <a href="https://github.com/voyager-so/physika/releases"><img alt="latest release" src="https://img.shields.io/github/v/release/voyager-so/physika?label=release&color=black"></a>
  <img alt="Blender 4.5+" src="https://img.shields.io/badge/Blender-4.5%2B-black?logo=blender&logoColor=white">
  <img alt="macOS, Linux, Windows" src="https://img.shields.io/badge/macOS%20%C2%B7%20Linux%20%C2%B7%20Windows-black">
  <a href="#licence"><img alt="licence: engine MIT or Apache-2.0, Blender add-on GPL-3.0" src="https://img.shields.io/badge/licence-MIT%20%2F%20Apache--2.0%20%C2%B7%20add--on%20GPL-black"></a>
  <a href="https://discord.com/invite/voyagerai"><img alt="Discord" src="https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white"></a>
  <a href="https://x.com/ravisparikh"><img alt="Follow @ravisparikh on X" src="https://img.shields.io/badge/X-@ravisparikh-black?logo=x&logoColor=white"></a>
</p>

<p align="center"><b>The free, open-source physics engine for AI agents, starting in Blender.</b></p>

<p align="center">
  <a href="docs/cloth.md">Cloth</a>, <a href="docs/soft-body.md">soft bodies</a>, <a href="docs/hair.md">hair</a>, <a href="docs/particles.md">particles</a>, <a href="blender/README.md#fracture">destruction</a> and rigid bodies.
  Keep your Blender setup and press bake, or write the scene in Python.
</p>

<p align="center">
  <a href="#paste-this-into-your-agent">Get started</a> ·
  <a href="#examples">Examples</a> ·
  <a href="docs/benchmarks.md">Benchmarks</a> ·
  <a href="skills/physika/SKILL.md">Agent manual</a> ·
  <a href="python/README.md">Command line</a> ·
  <a href="https://discord.com/invite/voyagerai">Discord</a>
</p>

<p align="center">
  <a href="examples/tower-split"><img src="docs/images/hero.webp" width="800" alt="The same 20,175-piece building and wrecking balls baked twice. Left, the structure sags before impact in Blender. Right, it stands until impact in Physika."></a>
</p>

<p align="center">
  Same building, same wrecking balls. Watch the base before impact.
  <a href="examples/tower-split">Run the comparison</a>.
</p>

<a id="ways-to-use-physika"></a>

## Three ways to use Physika

| | Best for | Start |
| --- | --- | --- |
| **Agent or CLI** | Describe the shot or run a headless bake with [JSON reports](python/README.md) | [Copy the prompt](#paste-this-into-your-agent) or install the skill with `npx skills add voyager-so/physika` |
| **Blender** | Bake rigid bodies or import [Fluid domains](docs/bake-with-physika.md), [Cloth, Soft Body and hair](docs/drop-in.md) or [particles](docs/particles.md) | [Install the extension](#install) |
| **Plain Python** | Build a scene, resume a take and export USD, Alembic, [glTF or VAT](docs/game-engines.md) | [Bake a wall](docs/standalone.md) |

## New in 0.4: everything soft

Select the object, keep its modifiers and bake. Physika reads the settings you already have and
plays the result back in Blender.

| | What it does | Start |
| --- | --- | --- |
| **Cloth** | Blender's own Cloth modifier with real fabrics: cotton, denim, silk, jersey. Pins, wind, sewing, pressure, no layer goes through another | Physics Properties → Cloth → **Bake with Physika** · [Guide](docs/cloth.md) |
| **Soft bodies** | What has an inside is solid all the way through, so jelly squashes and flesh keeps its volume, also with small holes in the mesh. Sheets and wires are springs, as in Blender | Physics Properties → Soft Body → **Bake with Physika** · [Guide](docs/soft-body.md) |
| **Hair and fur (preview)** | Particle hair and Curves, each in its own panel. How it moves can still change | Hair Dynamics → **Bake with Physika** · [Guide](docs/hair.md) |
| **Particles** | Sparks, rain, debris and flocks of boids, with moving emitters and force fields | Particle Properties → **Bake particles with Physika** · [Guide](docs/particles.md) |
| **Tears** | Cloth rips along edges that you mark, seams burst, pins let go. In plain Python folds and dents can stay, too | Cloth → Physika → **Tear Strength** · [Guide](docs/tearing.md) |
| **Attachments** | Hang, glue, stitch and tie things together, with links that break under load | [Five examples](docs/constraints-in-five-examples.md) |

A Soft Body with an inside bakes as a solid. Choose **Material Model → Springs** for a net of springs as in Blender.
[Which setups it bakes](docs/drop-in.md) · [What it can't do](docs/limits.md)

## Examples

After [installation](#install), download and extract this repository using **Code → Download ZIP**
or clone it. Run the example from the repository root with `blender` on your `PATH`.
Change `