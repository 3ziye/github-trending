<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/logo-dark.svg">
    <img src="docs/brand/logo-light.svg" width="400" alt="rea-games">
  </picture>
</p>

<p align="center"><sub>Made in Türkiye 🇹🇷 by <a href="https://github.com/erkamyaman">erKam Yaman</a> · <a href="https://github.com/sponsors/erkamyaman">❤️ Sponsor me</a> · <a href="#sponsors">Sponsors</a> · <a href="LICENSE">MIT</a><br>Sponsored by <a href="https://coderabbit.link/er-kam"><img src="docs/assets/brands/coderabbit.png" width="22" height="22" align="absmiddle" alt=""> <b>CodeRabbit</b></a></sub></p>

<p align="center">Also by me: <a href="https://github.com/erkamyaman/rust-anything"><b>rust-anything</b></a>, rewrite your app in Rust and prove it still behaves the same.</p>

<p align="center">
  <img src="docs/assets/2048.gif" alt="The original 2048 and the rebuild side by side, same moves, boards identical in every frame" width="820">
  <br><sub>The original 2048 (left) and a rebuild (right), same moves, same random numbers: the boards match on every move.</sub>
</p>

<p align="center">
  <img src="docs/assets/dino.gif" alt="The original Chrome Dino and the rebuild side by side, same inputs, identical state every frame" width="820">
  <br><sub>Chrome's Dino: 1,800 steps, 23 obstacles, a pterodactyl, then a crash. Obstacle positions, dino height, crash and score match on every step.</sub>
</p>

<p align="center">
  <img src="docs/assets/canvas-bird.gif" alt="The original Canvas Bird and the rebuild side by side; every draw call of every frame is identical" width="760">
  <br><sub>Canvas Bird: the original's state is private, so its draw calls are compared instead: all 1,140 steps match.</sub>
</p>

<p align="center">
  <img src="docs/assets/blocks.gif" alt="The original Blocks and the rebuild side by side, identical state every frame" width="760">
  <br><sub>Blocks: 36 runs against the original, 104,208 frames in total. The grid, the current and next pieces, the score and the row count match on every frame.</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-555" alt="MIT license">
  <img src="https://img.shields.io/badge/games-10-2563EB" alt="10 games">
  <img src="https://img.shields.io/badge/recorded%20inputs-850%2C252-E2862A" alt="850,252 recorded inputs">
  <img src="https://img.shields.io/badge/runs%20in-Claude%20Code%20·%20Codex-6E40C9" alt="Runs in Claude Code and Codex">
</p>

Part of a family: [rea](https://github.com/morluto/rea) takes software apart, [rea-video](https://github.com/JuneYaooo/rea-video)
does it for video, [craft-anything](https://github.com/storytold/craft-anything) rebuilds apps, and
[rust-anything](https://github.com/erkamyaman/rust-anything) proves a Rust rewrite behaves like the original.
**rea-games does it for games.**

## Play the rebuilds

In your browser, no install: **[erkamyaman.github.io/rea-games](https://erkamyaman.github.io/rea-games/)**

Each is written from a behavior spec (`GAME.md`), draws its own art, and passes its recording.

| Game | Original | Play | Verified |
|---|---|---|---|
| 2048 | [gabrielecirulli/2048](https://github.com/gabrielecirulli/2048), MIT | [play it](https://erkamyaman.github.io/rea-games/play/2048.html) | 19 cases, 24,044 inputs: web, Godot, Rust (Bevy) and Unity ports |
| Dino | Chrome's offline dinosaur ([copy](https://github.com/wayou/t-rex-runner), BSD-3) | [play it](https://erkamyaman.github.io/rea-games/play/dino.html) | 29 cases, 63,000 inputs: web, Godot and Rust (Bevy) ports |
| Canvas Bird | [giotiskl/Canvas-Bird](https://github.com/giotiskl/Canvas-Bird), MIT | [play it](https://erkamyaman.github.io/rea-games/play/canvas-bird.html) | 30 cases, 68,409 inputs: web, Godot and Rust (Bevy) ports |
| Blocks (falling blocks) | [jakesgordon/javascript-tetris](https://github.com/jakesgordon/javascript-tetris), MIT | [play it](https://erkamyaman.github.io/rea-games/play/blocks.html) | 36 cases, 104,208 inputs: web, Godot and Rust (Bevy) ports |
| Bricks (brick breaking) | [jakesgordon/javascript-breakout](https://github.com/jakesgordon/javascript-breakout), MIT | [play it](https://erkamyaman.github.io/rea-games/play/bricks.html) | 37 cases, 209,600 inputs: web port |
| Paddles (two-paddle ball game) | [jakesgordon/javascript-pong](https://github.com/jakesgordon/javascript-pong), MIT | [play it](https://erkamyaman.github.io/rea-games/play/paddles.html) | 19 cases, 198,300 inputs: web port |
| Mines (mine-finding grid) | [Joeynoh/HTML5-Minesweeper](https://github.com/Joeynoh/HTML5-Minesweeper), MIT | [play it](https://erkamyaman.github.io/rea-games/play/mines.html) | 14 cases, 628 inputs: web and Godot ports |
| Cruel Mines (mines decided as you play) | [pwmarcz/kaboom](https://github.com/pwmarcz/kaboom), MIT | [play it](https://erkamyaman.github.io/rea-games/play/cruel-mines.html) | 14 cases, 3,163 inputs: web port; the SAT solver's layout choice comes from the recording ([why](games/cruel-mines/G