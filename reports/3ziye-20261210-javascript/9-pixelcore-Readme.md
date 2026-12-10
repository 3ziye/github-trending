# pixelcore

An Agent Skill for making lit, layered, living pixel art: games, films and seamless loops, stills, posters, UI
screens and animated characters, for any subject, from whatever you bring (words alone, a photo, a painting, pixel
art, a rough sketch, a screenshot of your own game, a clip), at any frame size and aspect. Nothing is drawn from
sprite sheets. Every frame is composed from a small set of general primitives: depth planes; surfaces with a shape,
a form and a material; light operators (key, fill, lamps, cast and contact shadow, haze, reflection, gloss, light
through, bloom); and motion operators for any painted shape. A bundled zero-dependency WebGL2 engine computes the
light, so it is never painted in, and snaps the lit frame to a deliberate palette. The skill teaches the method and
ships the engine plus headless tools for planning from a reference, capturing, recording and checking the work. The
subject, palette, layout and size always come from your prompt.

<p>
  <img src="skills/pixelcore/assets/gallery/made-with-engine/glasshouse-afternoon-loop.gif" alt="A glasshouse in afternoon sun, 6 second loop" width="42%">
  <img src="skills/pixelcore/assets/gallery/made-with-engine/clocktower-interior-dusk-loop.gif" alt="A clock tower interior at dusk, 6 second loop" width="56%">
</p>
<sub><b>Made with the engine</b>: each was made by one agent from a short brief, using only the shipped engine and scripts (6 s seamless loops).</sub>

## Install

```sh
npx skills add xikhar/pixelcore            # into the current project
npx skills add xikhar/pixelcore -g         # for your user, every project
npx skills add xikhar/pixelcore -a claude-code
```

Manual install: copy the folder `skills/pixelcore/` to `~/.claude/skills/pixelcore/` (Claude Code) or to your
agent's skills folder (for example `.agents/skills/pixelcore/`).

Upgrading: install it again the same way, or replace that folder. A project made with an earlier version holds its
own copy of the engine and keeps it until you replace the project's `engine/` folder. What changed, what to check
when upgrading and the known limits: [CHANGELOG.md](CHANGELOG.md).

## What you get

| part | where | what |
|---|---|---|
| guidance | `SKILL.md`, `references/*.md` | what a frame is made of (planes, shapes, forms, materials, light operators, motion operators) and how to choose each by a thing's properties; one method from any input to a plan, a blockout and region checks; how to animate any shape; the look's laws with their reasons; a clocked process with look rounds; formats, figures, sound, measurable checks; worked examples, fenced as examples |
| engine | `assets/engine/` | 146 plain ES modules, WebGL2 + Web Audio, no dependencies. Primitives: a layer stack with depth, parallax and haze per plane; one `paintSurface(shape, form, material)` for any surface on any plane (tilted planes with their own coordinates, round and relief forms, patterns that foreshorten and drop out when small); recipes and receding fields so nothing is stamped twice; material light props (receive, gloss, light through, reflect, unlit); deferred 2D light with a key set by two angles, lamps, bounce, cast and baked contact shadow, haze, shafts, spills from emitters, reflection about a line, bloom and a palette snap; fields, pivoted parts, warps, described and measured motions, cycles and states. Also: a figure kit with body plans and views, physics, cameras, an autopilot, a UI kit, audio with synth voices, an app framework with scripted input and a scriptable page contract. Every default length scales with the frame |
| first pages | `assets/pages/`, `assets/starter/` | one first page per deliverable (`still.js`, `loop.js`, `game.js`, `character.js`, `ui.js`): the plan as a first lit frame, a loop with its movers, a level that plays, a model sheet, a UI over a backdrop; and a deliberately plain grey demo scene to take apart, every placeholder marked `REPLACE ME` |
| scripts | `scripts/` | Node tools: `new-project` (`--kind <still, loop, film, game, character, ui>` for the first page, any `--size WxH`), `ref` (what one deliverable reads: `--route <kind>`, `--route <kind> --step <step>`; one section of a reference: `<file> <§>`), `serve`, `refkit` (a plan from a picture or a brief, a blockout, region-by-material and repeated-object checks, grid, palette, crop, sheet, compare), `round` (one look round: the budget clock and its verdict, the frame with crops, what is open, a look list, and a short NEXT block; `--handover` is the only way to hand over), `shot` (settled PNGs, one debug view per light operator, light sweeps, moments of one run, `--strict` for the error check), `record` (frame-stepped MP4 / GIF with scripted input and sound, a seam verdict and motion measures; `--pix-fmt yuv444p` for full colour per px), `look` (style metrics), `rigid` (background-light check), `node-run` (bake and step a page in Node; `--hold right --trace <n>` walks a game with one direction held), `build-