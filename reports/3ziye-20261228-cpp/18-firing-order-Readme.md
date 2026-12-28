# Firing Order

Engines you can drive from your terminal. Every sound is simulated live in C++, with no audio samples and no third-party libraries.

![The dashboard while driving the Grand Prix V10](media/screenshot.png)

**Demo** (starts muted, so turn the sound on):

https://github.com/user-attachments/assets/eb2bb415-10ad-444c-85fb-15b460aa483c

## Download

Get your system's file from the [latest release](https://github.com/Meenic/firing-order/releases/latest) and unpack it.

- **Windows:** 64-bit Intel or AMD. If Windows says it protected your PC, choose "More info", then "Run anyway".
- **macOS:** 11 or later, Apple Silicon or Intel. The program isn't signed by Apple, so run `xattr -c firing-order` once before you start it.
- **Linux:** x86-64, Ubuntu 22.04 or Debian 12 and newer. It needs ALSA (`libasound.so.2`), which most desktops already have.

## Drive

1. Open a terminal in the program's folder. It must be at least 80 x 24.
2. Run `./firing-order`, or just `firing-order` in the Windows Command Prompt.
3. Press `G` for the automatic gearbox and hold `W`. Or press `A` and let it drive itself.

| | Keys |
|---|---|
| **Pedals** | `W` or `↑` gas, `S` or `↓` brake, `V` clutch, `Space` blips the throttle, `0`-`9` hold it at a set position, from closed to full |
| **Gears** | `X` up, `Z` down, `G` automatic gearbox |
| **Engine** | `←` `→` change engine, `E` ignition, `K` cold start |
| **Sound** | `C` moves the microphone (outside, engine bay, cabin), `+` `-` volume, `R` records to a WAV file |
| **Other** | `A` drives itself, `T` traction control, `L` stalling, `Q` quit |

**Launch control:** in first gear, hold the brake and the gas together, then let go of the brake. It works on everything with a gearbox.

**Stalling** is off by default. Press `L` to turn it on: in a manual gearbox, releasing the clutch at idle with no gas then stalls the engine. Hold the clutch or shift to neutral, and press `E` to restart. Auto-drive and the automatic gearbox keep slipping the clutch so they do not stall.

**The g-meter** fills to the right when the car speeds up and to the left when it brakes.
The two numbers after `peak` show the hardest braking and strongest acceleration in g.
They hold until you change engines or restart the program.

**On Linux and macOS**, use a terminal that reports key releases, such as kitty, Ghostty or foot. WezTerm can too, once you set [`config.enable_kitty_keyboard = true`](https://wezterm.org/config/lua/config/enable_kitty_keyboard.html). Others work, but the pedals are less precise and you can't hold two at once, so there is no launch control.

### Controller (Windows)

On Windows the gamepad uses XInput. Xbox 360, Xbox One and Xbox Series controllers work directly; DualShock 4 and DualSense controllers work through an XInput wrapper such as DS4Windows or Steam Input.

| Xbox | DualShock / DualSense | Action |
|---|---|---|
| `RT` / `LT` | `R2` / `L2` | Gas / brake (analog) |
| `RB` / `LB` | `R1` / `L1` | Gear up / down |
| Left stick down | Left stick down | Clutch (analog) |
| `B` | Circle | Automatic gearbox |
| `X` | Square | Traction control |
| `Y` | Triangle | Auto-drive |
| `Start` | Options | Ignition |
| `A` | Cross | Cold start |
| `Back` | Share / Create | Microphone |
| D-pad left / right | D-pad left / right | Change engine |
| D-pad up / down | D-pad up / down | Volume up / down |
| `L3` / `R3` | `L3` / `R3` | Blip the throttle / record |

## The engines

| Type | For example |
|---|---|
| **V engines** | Muscle V8, Exotic V10, Grand Tourer V12 |
| **Sixes, fives and fours** | Turbo Straight-six, Rally Five-cylinder, 1.9 TDI |
| **Bikes and oddballs** | Superbike Four, Twin-rotor Rotary, Fart Engine |
| **Heavy and airborne** | Semi-truck Diesel, Radial Aircraft, Fighter-plane V12 |

Run `./firing-order --list` to see them all.

## How it makes sound

The program simulates each engine 96,000 times a second, and the sound comes out of that:

- Every cylinder has a volume, pressure, temperature and gas mass.
- Valves open by crank angle, and gas flows through them.
- Fuel burns, a little differently each time, and pushes the piston, which turns the crankshaft.
- Pressure waves run through the headers, mufflers and tailpipes and bounce off every joint.
- A clutch, gearbox, tyres and car set the load on the engine.

So the V8 burble comes from its firing order, and the boxer rumble from headers of unequal length. The physics is simplified: it aims for believable sound, not engineering accuracy.

## Write sound files

```sh
./firing-order --render 6 v10.wav 30        # 30 seconds of engine 6
./firing-order --render 6 cabin.wav 30 2    # the same from the cabin (0 outside, 1 engine bay)
./firing-order --render-all sounds 30       # every engine
```

## Build it yourself

It is one source file. With CMake, on any system:

```sh
cmake -S . -B build
cmake --build build --config Release
```

Or directly:

```sh
# Linux
g++ -O2 -std=c++17 firing-order.cpp -o firing-order -pthre