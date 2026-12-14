# Kerosene v0.12.0-alpha

<p align="center">
  <img src="https://github.com/user-attachments/assets/eb4a60bf-39e7-4843-a749-6da4acd803c0" alt="Kerosene.gg" width="55%">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/4e467427-6c80-4aa6-a0ea-96f444bb047e" alt="Kerosene menu: main menu, Player, Vehicle Mods, Vehicle Spawner and Menu Settings" width="100%">
</p>


<p align="center">
  <a href="https://www.youtube.com/watch?v=_8GTZNQ_laI"><b>▶ Watch the Kerosene 0.9.0 showcase</b></a>
</p>

A story-mode menu for **GTA VI** (Xbox Series build **1.0.2.1**) running under **VIctory**, **foxhound**, **darner**,
**larp** (CNF, and its forks: GIMZZY's build, larp-amd, Nerr, MiniXS, LarpCity, bandaid), **Ocean Drive** or **Vodka**,
built on the **ViceHook** SDK. Offline only.

**[Download the latest release](https://kerosene.gg/download/)** · [kerosene.gg](https://kerosene.gg) · **Source:** [GitHub](https://github.com/ACDevkit/Kerosene) (mirror: [git.kerosene.gg/ACDevKit/Kerosene](https://git.kerosene.gg/ACDevKit/Kerosene))

**Community:** [Discord](https://discord.gg/sDN7XhsYy7) · [Fluxer](https://fluxer.gg/FzUNNmdM) · [YouTube](https://www.youtube.com/@GetKerosene) · [X](https://x.com/KEROSENEGG)

| Your build | You download |
|---|---|
| **VIctory**, **foxhound**, **Ocean Drive**, **darner** | [`Kerosene-<version>-victory-darner.zip`](https://kerosene.gg/download/victory-darner) |
| **larp** (CNF) and its forks: GIMZZY's build, **larp-amd**, **Nerr**, **MiniXS**, LarpCity, **bandaid**; also **Vodka** | `Kerosene-<version>-larp.zip` from [kerosene.gg/download](https://kerosene.gg/download/) |

Not sure? Download either one and run `install.bat`: it finds your game and tells you if it's the wrong zip.

## New in 0.12.0

- **Training Levels** (Player > Jason & Lucia): strength, cardio and focus for Jason and Lucia, with locks, Max Out
  Training, and max health and stamina that follow the level. From Daniel210191's #134, codeApe-7's #160 and Syarx's
  #100; asked for by EgoHeroic (#168).
- **Spooner:** place objects, vehicles and peds from a free camera, with an object browser and full controller
  support. By [Kyuhl](https://github.com/Kyuhl) (#106).
- **Sandbox:** 24 toys for the world around you: Tornado, Black Hole, Vehicle Gun, Super Punch, Ground Slam and more.
  By [Gamen0ut](https://github.com/Gamen0ut) (#174), asked for by Randomx6hype (#126).
- **Spawn by Hash:** any vehicle, ped, object, clothing piece, part or weapon by its hash or name; Ctrl+V pastes into
  every text box (Gamen0ut's #121).
- **Every piece NPCs wear, in the Wardrobe:** 10,001 pieces (police, SWAT and military gear, novelty masks, animal
  costumes), masks that stay on, and outfits that keep everything worn. Peds in 27 categories.
- **Restore Character (Failsafe):** a restore point that brings back an invisible Jason or Lucia when nothing else does
  (#149, discussion #140).
- **Swap Character**, and no more getting stuck as the other lead after Match Body.
- **BuckMe money you can spend** (#53): from realKarasu's #98 and Størm's #125.
- **Reset Kerosene:** every setting, and both characters, back as they were (#101).
- **No more walking on the spot** in the Spooner, the freecam, Ghost Observer and Noclip.

Every change, with credits, is in the [changelog](CHANGELOG.md).

## Install

1. Download the zip for your build (the table at the top) from [kerosene.gg/download](https://kerosene.gg/download/).
2. Extract it and double-click **`install.bat`**: **[1]** finds your game, or **[2]** drag in your emulator's .exe
   ([which one?](#which-exe-do-i-drag-in)). It backs up what it replaces, needs no admin rights and nothing from the
   internet.
3. Start the game and press the menu key:

| Emulator | Menu key |
|---|---|
| VIctory, foxhound, Ocean Drive | **F7** |
| darner | **F6** |
| larp, GIMZZY's build, larp-amd, LarpCity, MiniXS, bandaid, Vodka | **F4** |
| Nerr | **F5** |
| Any, on a pad | **RB + d-pad left** (R1 + left) |

### Which .exe do I drag in?

**1. Find it.** Start the game, press **Ctrl+Shift+Esc**, go to **Details** and find your emulator's .exe (the table
below says which one).


<p align="center">
  <img src="https://github.com/user-attachments/assets/5c43d157-2083-472a-81ad-18f623a956c4" alt="Task Manager's Details tab with larp.exe selected" width="100%">
</p>

**2. Open its folder.** Right-click it and pick **Open file location**: a folder opens with the .exe selected. Leave
that folder open and close the game.

<p align="center">
  <img src="https://github.com/user-attachments/assets/2d5fd303-1e26-4acd-b3f0-8b48de2f9c75" alt="Right-click larp.exe, Open file location: its folder opens with larp.exe selected" width="100%">
</p>

**3. Drag it in.** Run `install.bat`, press **2**, drag that .exe onto the window and press **Enter**.
<p align="center">
  <img src="https://github.com/user-attachments/assets/3d3e0033-87cf-4ef2-8147-54eb56b41ba0" alt="install.bat: press 2, drag larp.exe in, press Ent