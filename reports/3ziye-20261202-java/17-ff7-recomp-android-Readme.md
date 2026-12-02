<p align="center"><img src="docs/images/banner.png" alt="FF7Recomp: FINAL FANTASY VII, native Android recomp. The app icon, the Buster Sword planted under a burning sky as a turquoise meteor falls"></p>

# FF7Recomp

FINAL FANTASY VII (PC, the Steam release) statically recompiled to native ARM64 Android, rendered by
[FFNx](https://github.com/julianxhokaxhiu/FFNx) on Vulkan (or OpenGL ES), with a 7th Heaven-style mod launcher.
Built for the AYN Thor (dual screen), and meant to run on other Android handhelds and phones.

> **This repository and the APK contain no game code or data.** You need your own copy of FINAL
> FANTASY VII (the Steam release). The app recompiles **your** `ff7_en.exe` on your device, once;
> nothing derived from the game is ever published here.
> Not affiliated with or endorsed by Square Enix. FINAL FANTASY is a trademark of Square Enix.

![FF7Recomp on the AYN Thor: Cosmo Canyon on the top screen; the party, items, location, playtime and the touch deck on the bottom screen](docs/images/dual-screen-field.jpg)

## Made with AI

**This project was built with AI, start to finish.** I wanted a working way to play a modded
FF7 on my AYN Thor, and over a weekend I directed an AI coding agent (Anthropic's Claude, in
Claude Code) to build it. The AI wrote essentially all of the code here: the recompilation
pipeline, the Android port of FFNx, the launcher, the on-device build and these docs. My part
was deciding what to build, testing every step on the Thor, and saying what worked and what
did not. Commits are credited to Claude for that reason.

I know AI-written code is a real point of contention, so here it is up front:

- **It has not been reviewed line by line by an experienced human developer.** It works on my
  Thor: the game boots, plays and runs mods, but expect rough edges and bugs.
- **The hard parts were built by people.** FFNx, pcrecomp and nfsu2-recompiled, 7th Heaven,
  bgfx, and every mod in the catalogs are human work that this project stands on (see
  [Credits](#credits-and-licenses)). Please support those projects.
- **I am making it public to improve it,** and so people can play it. Bug reports, testing on
  other devices, reviews and fixes are all welcome, from people and from people using AI tools.

If AI-made software is not something you want to run or contribute to, that is a fair choice,
and I would rather you know before you install it.

## What you get

- The game running natively (no emulation, no Wine/FEX), at 30, 60 or 120 FPS, or 60 FPS with
  battles at 30 for devices that slow down in battle.
- A launcher: import your game files, browse and install mods from the 7th Heaven catalogs
  (.iro, .zip, .7z), set mod order and options, settings, save states, achievements. It plays
  FF7's own menu sounds (or your mods' versions of them).
- 16:9 widescreen, controller support (A confirms, B cancels), save states.
- Keyboard support: arrow keys or number pad move; Enter, Space or Z confirm; Backspace or X
  cancel; Tab or C open the menu; V is Square; Q/Page Up and E/Page Down are L1/R1; 1/Home
  and 3/End are L2/R2; Esc or P is Start; Shift or Insert is Select.
- English, French, German or Spanish (**Settings** → **Language**), from the languages
  your Steam copy includes. Mods that replace text stay in their own language (most are English).
- On-screen touch controls for devices with one screen and no controller (D-pad, A/B/X/Y,
  L1/L2/R1/R2, Start/Select); they hide when a controller is used. **Settings** → **On-screen
  controls**: Automatic, Always or Off, their size and place, and which buttons are shown.
- On screens wider than 16:9 (most phones), **Settings** → **Display** → **16:9, stretched to fill** removes the
  black bars at the sides.
- **Everything stretched to fill** (**Settings** → **Display**) stretches the whole 4:3 picture to the screen,
  fields and movies too.
- Frame generation (**Settings** → **Frame generation**): up to 60 frames a second shown while the game
  keeps its own speed, with your own copy of Lossless Scaling (not included). Off by default; it adds
  some delay.
- Button swaps (**Settings** → **Controller**): any controller or keyboard button can work as any other.
- A CRT filter (**Settings** → **Display**): scanlines and a phosphor mask, like an old TV.
- Renderer (**Settings** → **Display**): Vulkan (default) or OpenGL ES, for GPUs whose Vulkan driver
  has trouble with the game.
- Portrait on phones (**Settings** → **Screen**): the game at the top; below it the party, location,
  enemy HP and a touch deck (menu, save/load state, speed), then the on-screen controls.
- One screen held sideways: a button over the game (**Settings** → **Screen** → **Button for the panels**)
  opens the panels described next and closes them again; drag it to move it.
- On the AYN Thor's bottom screen: party status, location, enemy HP in battle, a touch deck
  (menu, save/load state, speed, random battles, battle enhancement); it dims during cutscenes.
