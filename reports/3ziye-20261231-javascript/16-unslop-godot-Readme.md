<!-- Built with github-readmes. The pictures are generated files, edit the spec and build again. -->

<a id="top"></a>

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (min-width: 760px)" srcset="readme/art/godot.lg.still.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="readme/art/godot.sm.still.svg">
    <source media="(min-width: 760px)" srcset="readme/art/godot.lg.svg">
    <img src="readme/art/godot.sm.svg" alt="Unslop Godot · Catch Godot bugs before players do">
  </picture>
</p>

<div align="center">

# UNSLOP-GODOT

<p align="center">
<a href="package.json" title="Version 0.3.0"><picture><source media="(min-width: 760px)" srcset="readme/pins/version.lg.svg"><img src="readme/pins/version.sm.svg" alt="Version 0.3.0"></picture></a>
<a href="#quick-start" title="Node ≥ 20"><picture><source media="(min-width: 760px)" srcset="readme/pins/node.lg.svg"><img src="readme/pins/node.sm.svg" alt="Node ≥ 20"></picture></a>
<a href="LICENSE" title="License MIT"><picture><source media="(min-width: 760px)" srcset="readme/pins/license.lg.svg"><img src="readme/pins/license.sm.svg" alt="License MIT"></picture></a>
<br>
<a href="skills/unslop-godot/references/slop-catalog.md" title="Rules 74"><picture><source media="(min-width: 760px)" srcset="readme/pins/rules.lg.svg"><img src="readme/pins/rules.sm.svg" alt="Rules 74"></picture></a>
<a href="#how-we-test-it" title="Stable Godot releases 27"><picture><source media="(min-width: 760px)" srcset="readme/pins/engines.lg.svg"><img src="readme/pins/engines.sm.svg" alt="Stable Godot releases 27"></picture></a>
<a href="#moving-to-godot-48" title="Godot 4.8"><picture><source media="(min-width: 760px)" srcset="readme/pins/godot.lg.svg"><img src="readme/pins/godot.sm.svg" alt="Godot 4.8"></picture></a>
</p>

</div>

**Let your AI hit Play before it says “fixed”**

Unslop Godot lets Codex, Claude Code and Cursor test fixes in a copy of your game. Your agent reads Godot’s errors directly, so you can stop pasting logs into chat.

**[Install](#quick-start)** · [Demo](#try-the-demo) · [Upgrade](#moving-to-godot-48) · [CLI](#commands)

### Two ways to lose a run

<p align="center">
  <a href="examples/store-review/scripts/player.gd#L4"><img src="readme/art/checkpoint.svg" width="406" align="top" alt="Checkpoints fail after export. Move saves from res://saves to user://saves"></a>
  <a href="examples/slop-arena/scripts/pause_menu.gd#L13"><img src="readme/art/pause.svg" width="406" align="top" alt="Resume stops responding. Change the pause menu’s Process Mode from Inherit to When Paused"></a>
</p>

Unslop Godot caught both bugs in the demo projects without launching the game.

<details>
<summary>Preview both fixes<br>&nbsp;</summary>

After [installation](#quick-start), run these from the tool checkout. Both commands show the changes without writing to your files.

```sh
node skills/unslop-godot/scripts/unslop.mjs fix examples/store-review --only K007 --tier review --dry-run
node skills/unslop-godot/scripts/unslop.mjs fix examples/slop-arena --only L010 --tier review --dry-run
```

**Checkpoints**

In the editor, [the save code](examples/store-review/scripts/player.gd#L23-L26) can create a folder inside the project. After export, that folder is read-only. The patch puts checkpoints in the player’s writable data folder.

**Pause menu**

The game freezes [the menu](examples/slop-arena/scenes/pause_menu.tscn) along with the action. The patch lets the menu listen for clicks while the game is paused. The [keyboard shortcut](examples/slop-arena/scripts/main.gd#L43-L46) lives on a different node and needs a separate fix.

</details>

### Why do enemies move faster on your friend’s PC?

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (min-width: 760px)" srcset="readme/art/race.lg.still.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="readme/art/race.sm.still.svg">
    <source media="(min-width: 760px)" srcset="readme/art/race.lg.svg">
    <img src="readme/art/race.sm.svg" alt="In three seconds the enemy moves 180 pixels at 30 FPS and 864 pixels at 144 FPS. With the fix, both runs cover about 360 pixels">
  </picture>
</p>

We ran [the same scene](tests/fixtures/probe/lab/main.tscn) for three seconds in Godot 4.8. The enemy moved **180 pixels at 30 FPS** and **864 pixels at 144 FPS**. [See the measurements](readme/probe.json)

[This line](tests/fixtures/probe/lab/enemy_bad.gd#L4) moves the enemy two pixels per frame. More frames mean a faster enemy. Here’s how to keep the speed you get at 60 FPS.

```diff
-func _process(_delta: float) -> void:
-    position.x += 2
+func _process(delta: float) -> void:
+    position.x += 120.0 * delta
```

`delta` is the time since the last frame. [The corrected script](tests/fixtures/probe/lab/good_delta.gd) moves about **360 pixels** in both runs. [Run this test yourself](#reproduce-the-frame-rate-bug)

## Quick start

You need **Node.js 20+** and Git.