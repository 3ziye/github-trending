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
  Bake Blender Cloth with Physika. Simulate liquids, rigid bodies and fracture in Blender or Python.
  Smoke and fire are available in Preview.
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
| **Blender** | Bake rigid bodies or import [Fluid domains](docs/bake-with-physika.md) and [Cloth modifiers](docs/cloth.md) | [Install the extension](#install) |
| **Plain Python** | Build a scene, resume a take and export USD, Alembic, [glTF or VAT](docs/game-engines.md) | [Bake a wall](docs/standalone.md) |

<!-- Insert approved release reel and stills here. -->

## Examples

After [installation](#install), try a four-frame bake. Change `physika` to `blender` for the built-in
solver or remove `--tiny` for the complete shot.

```sh
blender -b --disable-autoexec --python-exit-code 1 -P examples/run.py -- tower-split physika --tiny
```

<table>
<tr><td align="center" valign="top" width="33%"><a href="examples/million-dominoes"><img src="docs/images/gallery/million-dominoes.webp" width="260" alt="994,098 dominoes"></a><br><b>994,098 dominoes</b><br><a href="docs/benchmarks.md#million-dominoes">Branching chains</a></td><td align="center" valign="top" width="33%"><a href="examples/avalanche"><img src="docs/images/gallery/avalanche.webp" width="260" alt="100,000 rocks"></a><br><b>100,000 rocks</b><br><a href="docs/benchmarks.md#avalanche">Check terrain contact</a></td><td align="center" valign="top" width="33%"><a href="examples/implosion"><img src="docs/images/gallery/implosion.webp" width="260" alt="A 20-storey implosion"></a><br><b>A 20-storey implosion</b><br>7,448 pieces with dust and debris (experimental)</td></tr>
<tr><td align="center" valign="top" width="33%"><a href="examples/supermarket"><img src="docs/images/gallery/supermarket.webp" width="260" alt="2,376 products"></a><br><b>2,376 products</b><br><a href="docs/benchmarks.md#supermarket">Check shelf stability</a></td><td align="center" valign="top" width="33%"><a href="examples/galton"><img src="docs/images/gallery/galton.webp" width="260" alt="20,032 steel balls"></a><br><b>20,032 steel balls</b><br><a href="docs/benchmarks.md#galton-board">Galton board</a> through 748 pins</td><td align="center" valign="top" width="33%"><a href="examples/bowling"><img src="docs/images/gallery/bowling.webp" width="260" alt="5,151 pins"></a><br><b>5,151 pins</b><br><a href="docs/benchmarks.md#bowling">Pin collisions</a></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="examples/earthquake"><img src="docs/images/gallery/earthquake.webp" width="26