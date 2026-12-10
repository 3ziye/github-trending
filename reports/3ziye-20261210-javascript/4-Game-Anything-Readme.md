<div align="center">

English · [简体中文](README_zh.md)

<img src="assets/readme/avatar.webp" width="96" height="96" alt="Game-Anything logo">

<h1>Game-Anything: Play Games. Learn Anything</h1>

<p><strong>Turn anything you want to learn into an interactive game—with AI.</strong></p>

<p><strong>"寓教于乐，玩中学，学中玩"</strong></p>

<p><a href="https://agx.cool/"><img src="assets/readme/agx-mark.svg" height="28" align="absmiddle" alt="AGX logo"></a> <a href="https://agx.cool/"><b>AGX: Agent-native Gaming Platform for Learning</b></a></p>

<!-- BEGIN SITE BADGES -->

[![Node.js 20.10 or later](https://img.shields.io/badge/Node.js-20.10%2B-339933?style=flat&logo=nodedotjs&logoColor=white)][node-requirement] [![Python 3.10 or later](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat&logo=python&logoColor=white)][python-requirement] [![CI workflow](https://img.shields.io/github/actions/workflow/status/HKUDS/Game-Anything/test.yml?style=flat&logo=githubactions&logoColor=white&label=CI)][ci-workflow] [![MIT License](https://img.shields.io/badge/License-MIT-yellow?style=flat)][project-license]

<!-- END SITE BADGES -->

[![Play on GameHub](https://img.shields.io/badge/Play-on%20GameHub-D97706?style=flat&logo=googlechrome&logoColor=white)][gamehub] [![Make your own](https://img.shields.io/badge/Make-your%20own-57534E?style=flat&logo=gnubash&logoColor=white)](#make-your-own-game) [![WeChat Group](https://img.shields.io/badge/WeChat-Join%20Group-07C160?style=flat&logo=wechat&logoColor=white)](#wechat-group)

[Learn by Playing](#learn-by-playing) · [Build Your Own Game](#make-your-own-game) · [Explore GameHub](#gamehub-build-a-game-submit-a-pr-share-it-with-everyone) · [Quick Start](#quick-start) · [AI Practice](#ai-practice)

</div>

## Learn by Playing

**Learn through play, and apply your knowledge in realistic interactive game environments.**

- 🎮 **Learn through decisions:** Apply concepts directly instead of memorizing them.
- ⚡ **Get immediate feedback:** See how each choice affects the outcome.
- 🔁 **Improve through replay:** Experiment, adapt, and try different strategies.
- 🧠 **No passive quizzes:** The knowledge is embedded in the rules of the game.

<table>
<tr>
<td width="33%" valign="top">
<img src="games/sorter/store/play.gif" width="100%" alt="Big-O Warehouse gameplay"><br>
<b>Algorithms → Big-O Warehouse</b><br>
Choose sorting methods and experience <strong>best-case, worst-case, and n log n complexity</strong> through real comparisons.
</td>

<td width="33%" valign="top">
<img src="games/harmony/store/play.gif" width="100%" alt="Street Band gameplay"><br>
<b>Music Theory → Street Band</b><br>
Choose chords and discover how <strong>tonic, subdominant, and dominant functions</strong> shape a melody.
</td>

<td width="33%" valign="top">
<img src="games/objection/store/play.gif" width="100%" alt="Objection! gameplay"><br>
<b>Courtroom Evidence → Objection!</b><br>
Identify <strong>hearsay, leading questions, and relevance</strong> through courtroom play.
</td>
</tr>
</table>

## What You Can Learn with Game-Anything

Game-Anything turns knowledge learning into interactive game challenges across:
<table>
<tr>
<td>🤖 <strong>AI and Computer Science</strong></td>
<td>🚆 <strong>Transport and Urban Planning</strong></td>
<td>⚛️ <strong>Physics and Engineering</strong></td>
<td>🧬 <strong>Life Science and Medicine</strong></td>
<td>🧪 <strong>Chemistry and Materials Science</strong></td>
</tr>
<tr>
<td>🌍 <strong>Earth Science and Environmental Studies</strong></td>
<td>🧠 <strong>Social Science and Psychology</strong></td>
<td>🗣️ <strong>Language and Linguistics</strong></td>
<td>🎨 <strong>Design and Arts</strong></td>
<td>💼 <strong>Business and Economics</strong></td>
</tr>
</table>

## 📰 News

- **2026-12-10** 🎨 **Design before templates, generated art by default, and three more coding agents** — A one-line request now gets a designed experience before any template: a separate reviewer scores the concepts on an eight-part rubric, and a design that walks the player through the topic's procedure, or marks the next move on screen, is vetoed. Every genre template passes `ga verify` as created, and each new game writes its own art bible, makes key art first and derives backdrops, cast and props from it (`ga art`). Gemini CLI, Antigravity CLI and DeepSeek Harness join as review hosts; Gemini and Antigravity also judge screenshots and play arena turns.
  `ga assets gen --provider meshy` makes textured 3D models with your own Meshy key ([@ChenZiHong-Gavin](https://github.com/ChenZiHong-Gavin), [#5](https://github.com/HKUDS/Game-Anything/pull/5)), and every generation provider is now one file, so you can add your own (`ga assets providers`). More from the community: Piece by Piece, Street Band and Truss Me! leave Space and Enter to a focused button, Space Courier keeps the run when you switch language, Not One Atom's balance sits level only when every element balances, and model-call tests run when Node's path has a spac