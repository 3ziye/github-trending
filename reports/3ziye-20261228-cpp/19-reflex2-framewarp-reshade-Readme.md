# FrameWarp for Cyberpunk 2077

FrameWarp is a ReShade add-on that uses NVIDIA Reflex 2 Frame Warp to update your view with recent mouse or controller input just before display. Camera turns can feel faster even when the game renders at a lower frame rate. Clicks, movement and the game simulation still run on the game's schedule.

**[Download v0.6.0](https://github.com/chasmlol/reflex2-framewarp-reshade/releases/tag/v0.6.0)** · [Manual install](docs/manual-install.md) · [Settings](#settings) · [Troubleshooting](#troubleshooting) · [Discord](https://discord.gg/zd5C6dv3y)

> **Enable DLSS and DLSS Frame Generation in Cyberpunk's graphics settings.** The separate **Frame generation** checkbox in ReShade is optional. [Why are there two switches?](#first-launch)

## Install or update

Use Windows 10 or 11 x64, a GeForce RTX GPU with DLSS Frame Generation available in Cyberpunk, and ReShade with **full add-on support**. Tested on Cyberpunk 2077 PC 2.51 (Steam `3.0.5832351`) with ReShade 6.8.0. Game updates can affect camera and HUD support.

Close Cyberpunk and choose **one** download.

| Download | Best for |
|---|---|
| [FrameWarp-Setup.exe](https://github.com/chasmlol/reflex2-framewarp-reshade/releases/download/v0.6.0/FrameWarp-Setup.exe) | **Easy install or update.** Finds Cyberpunk and installs missing dependencies. Launch your game normally afterwards. |
| [FrameWarp-v0.6.0.zip](https://github.com/chasmlol/reflex2-framewarp-reshade/releases/download/v0.6.0/FrameWarp-v0.6.0.zip) | **Manual install.** Includes the add-on, [instructions](docs/manual-install.md) and optional download scripts. |
| [FrameWarp.addon64](https://github.com/chasmlol/reflex2-framewarp-reshade/releases/download/v0.6.0/FrameWarp.addon64) | **Manual update.** If the dependencies are already installed, replace only this file in `Cyberpunk 2077\bin\x64`. |

### Using setup

1. Run the unsigned Windows installer. Check the game folder or browse to `bin\x64\Cyberpunk2077.exe`.
2. Select **Install FrameWarp** or **Update FrameWarp**. Leave existing files in place. Setup keeps your settings and skips Steam sign-in when it verifies `nvngx_latewarp.dll` in the game folder.
3. If the runtime is missing, setup can reuse a copy from THE FINALS or **Use a local NVIDIA file**. Otherwise add [THE FINALS](https://store.steampowered.com/app/2073850/) to your Steam library for free. Scan the QR code with Steam Guard and approve the DepotDownloader sign-in you started. Only the runtime file is requested from the game.

Setup includes FrameWarp, checks GitHub for updates and verifies file hashes. It fetches ReShade 6.8.0, Microsoft's x64 shader compiler files and [DepotDownloader](https://github.com/SteamRE/DepotDownloader) as needed. If it flags an existing graphics mod, check which files that mod needs before replacing anything. You can use the [manual route](docs/manual-install.md) with a compatible ReShade installation.

## First launch

1. In **Cyberpunk → Settings → Graphics**, turn on **DLSS** (DLAA works too) and **DLSS Frame Generation**. FrameWarp uses DLSS for depth and the game's Frame Generation setting to receive the scene without the HUD.
2. Load a save. Open **Home → Add-ons → Frame Warp**. Leave **Frame generation** unchecked for warp alone, or check it and choose a **Multiplier** to display generated frames too.
3. Close the menu and pan past a nearby object. Press **F10** to compare Frame Warp on and off. Your base FPS cap stays in effect either way.

## Settings

Fresh installs use the defaults below. Updates keep saved choices in `ReShade.ini` and the existing FrameWarp text files.

| Setting | Default | What to change |
|---|---|---|
| Frame Warp | On | Press **F10** to toggle during play. |
| Frame generation | Off | Enable to warp generated frames. Available multipliers depend on your GPU and game files. |
| Frame generation timing | Original | If you see outlines, ghosting or judder when turning with frame generation, try [Spaced](#frame-generation-timing). |
| Base FPS cap | Off | Limit real frames before generation. [Choosing a cap](#base-fps-cap) |
| Draw ahead | 0.70 | **Page Up / Page Down** adjust prediction by 0.10 for all cameras. Lower it if the view overshoots when you stop. |
| Input delay | 0 ms | Increase to reduce edge smearing at the cost of a slower mouse turn. |
| Edge blur | Off | Soften the exposed strip at the edge of the screen. |
| Controller | On | Follow the game's right-stick turn rate when the look code is available. |
| Movement | Off | Include first-person position changes on real frames. |
| Extra frames | Off | Reuse the latest frame with updated aim. [Restrictions and overlay conflicts](docs/advanced.md#extra-frames) |
| Counters | Small on, big off | Under **Advanced**, use **Hide the small counters** and **Big fps and latency** independently. Both checkboxes start unchecked. |

### Frame generation timing

With **Frame generation** checked, look below **Multiplier**. **Original** spaces input sample