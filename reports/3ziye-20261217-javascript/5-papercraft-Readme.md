# papercraft

An agent skill for building games, interactive scenes, web pages, animations and videos in one handcrafted
**pop-up papercraft style**, for any subject: printed cardstock pieces with thin cut edges that fold up on hinges from
a printed ground, soft layered shadows coloured by the world, a tilt-shift macro lens looking down into the world,
calm hinge motion and soft paper sounds.

[![An atlas opens into a paper stage and a whale lifts out of the page](skills/papercraft/assets/gallery/motion/atlas.webp)](skills/papercraft/references/gallery.md#10-paper-in-motion)

*The Library Below the Tide* · [Play the 10.2-second excerpt](skills/papercraft/assets/gallery/motion/atlas.mp4) · [See all six transitions](skills/papercraft/references/gallery.md#10-paper-in-motion)

It teaches the method and carries the hard-won numbers from a shipped three.js pop-up game: what makes a frame read as
a photographed paper model (matte paper, every print a small layered paper collage with contrasting accents, a thin
dark cut edge with a pale highlight on the lit side, soft shadows tinted by the world, a dense world of chunky pieces,
a tilt-shift macro lens), how to build any piece from a set of structure types you can extend (slotted crosses,
layered flats, folded boxes and prisms, domes, printed water, and built decks, bridges and stairs for anything walked
on), how paper moves, lives and sounds, how to build a character whose cards never cut into each other, and a
measure-and-critique loop.

Your prompt and your references decide the world: its palette, ground, buildings, creatures and weather. References
are one way to set the direction: a shot of a paper model can be the look target itself, while photos, sketches or a
moodboard give the theme and the designs, which the agent rebuilds in paper. Everything can be made in code.
The gallery pairs five worlds from the source game with their prompts. Sixteen more studies range from a
reef and a space station to a figure sheet and a working paper interface. The agent designs the pieces for
each new brief. The kit supplies the paper, layered print, hinges, light, lens, walking and life.

The same world renders in any frame: a 16:9 film, a 9:16 Reel, a square or 4:5 post, a 4K master, an ultrawide still
or a phone page. The lens keeps to the frame's short side, a vertical frame comes closer and keeps the subject clear
of the platform's captions, and prints and blur follow the resolution. `capture.py` renders stills and MP4 clips at
the standard sizes (`--size reel`, `square`, `4k`, ...).

## Install

```bash
npx skills add xikhar/papercraft
```

Or copy `skills/papercraft/` into your agent's skills folder. Works with any agent that supports
[Agent Skills](https://agentskills.io) (Claude Code, Codex, Cursor, Gemini CLI, OpenCode, ...). Then just ask for
something paper:

- "make our bakery landing page feel like a pop-up storybook"
- "a small three.js scene of a harbour town that folds up out of the ground"
- "a dome on Mars as a paper diorama, with a rover that pops up"
- "a 20-second paper diorama animation of a city waking up, rendered to mp4"
- "a night market on stilts over a lagoon, in the colours of the photos I attached"
- "a forest shrine from this moodboard; generate a few concept frames first and let me pick one"
- "an 8-second vertical Reel of a paper lighthouse town waking up at dawn"

## See how a scene unfolds

Open `skills/papercraft/assets/gallery/index.html` from a local copy. The album works offline.
Use **Motion** to step through four poses or play a short film excerpt with sound. In **Worlds**, compare
the play camera with a close-up. **Studies** shows materials, character parts, interiors and UI.
Open **Index** to browse each collection, or use the left and right arrow keys to turn the page.

[![The local Papercraft album with the whale, four keyframes and playback controls](skills/papercraft/assets/gallery/range/paper-ui.jpg)](skills/papercraft/references/gallery.md)

## Working with your own media or a generator

Papercraft works without a model account. Bring your own files, use a local or hosted model, or ask for fal
through its plugin, MCP or API. The [media guide](skills/papercraft/references/media-generation.md) explains
when images, video, 3D and sound help, how to use the results, and where to find fal's current instructions.

- "Build a folding harbour in code. Use my video for the timing of the drawbridge. Keep all files local."
- "Use my local image model to make a sheet of six paper boats, then mount them on hinged cards."
- "Use fal for one motion study of a clock unfolding. Build the final animation as an editable three.js scene."
- "Use this 3D tower as a guide for the silhouette. Build the roof from two printed panels that open on a crease."

## What is inside

```
skills/papercraft/
|-- SKILL.md                 the material model, direction from references, the paper spec, routing, workflow, checks
|-- references/              loaded o