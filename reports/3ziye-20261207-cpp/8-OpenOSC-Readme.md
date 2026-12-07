# OpenOSC

[![Total release downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbve%2FOpenOSC%2Fdownload-badges%2Fdownloads.json&query=%24.total&label=downloads&color=brightgreen&style=plastic)](https://github.com/bve/OpenOSC/releases)
[![ZT703S firmware downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbve%2FOpenOSC%2Fdownload-badges%2Fdownloads.json&query=%24.ZT703S&label=ZT703S%20downloads&color=brightgreen&style=plastic)](https://github.com/bve/OpenOSC/releases)
[![ZT706S firmware downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbve%2FOpenOSC%2Fdownload-badges%2Fdownloads.json&query=%24.ZT706S&label=ZT706S%20downloads&color=brightgreen&style=plastic)](https://github.com/bve/OpenOSC/releases)
[![Localized firmware ZIP downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbve%2FOpenOSC%2Fdownload-badges%2Fdownloads.json&query=%24.localized&label=localized%20downloads&color=brightgreen&style=plastic)](https://github.com/bve/OpenOSC/releases)
[![ESP32-C3 firmware downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbve%2FOpenOSC%2Fdownload-badges%2Fdownloads.json&query=%24.ESP32C3&label=ESP32-C3%20downloads&color=brightgreen&style=plastic)](https://github.com/bve/OpenOSC/releases)
[![Latest release](https://img.shields.io/github/v/release/bve/OpenOSC?style=plastic)](https://github.com/bve/OpenOSC/releases/latest)
[![GitHub stars](https://img.shields.io/github/stars/bve/OpenOSC?style=plastic)](https://github.com/bve/OpenOSC/stargazers)
[![Trending on Trendoday](https://trendoday.com/badge/github/repo/bve/openosc.svg?theme=dark)](https://trendoday.com/github/repo/bve/openosc)
<a href="https://upstar.dev/r/bve/OpenOSC"><picture><source media="(prefers-color-scheme: dark)" srcset="https://upstar.dev/badge/bve/OpenOSC/rank-card-dark.svg"><img alt="Upstar" src="https://upstar.dev/badge/bve/OpenOSC/rank-card.svg" width="250" height="55"></picture></a>
<a href="https://upstar.dev/t/embedded/week/2026-11-23"><picture><source media="(prefers-color-scheme: dark)" srcset="https://upstar.dev/badge/bve/OpenOSC/award/embedded-dark.svg"><img alt="Upstar: #3 Riser Of The Week in Embedded, November 23–29, 2026" src="https://upstar.dev/badge/bve/OpenOSC/award/embedded.svg" width="250" height="55"></picture></a>

Open-source firmware for the **ZT703S** and **ZT706S** handheld oscilloscope multimeters.

OpenOSC replaces the stock application with its own oscilloscope, multimeter and signal generator
firmware. It also adds a small Recovery bootloader that updates the firmware from a USB drive.

**Documentation:** the [wiki](https://github.com/bve/OpenOSC/wiki) has a user guide for every
instrument, the SCPI reference, troubleshooting and pages for contributors.

> **Status:** work in progress. ZT703S is the main development and test device.
> **ZT706S:** I don't have one. Users run it, but many features are untested on that model.
> **Clones of the ZT703S and ZT706S** should work too: install the files for the model they are based on.
> If something does not work on a clone, please [open an issue](https://github.com/bve/OpenOSC/issues/new/choose).

> [!WARNING]
> **OpenOSC is in active development.** Use the stock firmware if you need its established operation.
>
> **I take no responsibility for bricked or damaged devices.** You install this firmware entirely
> at your own risk.

> [!NOTE]
> **You can always go back to the stock firmware.** OpenOSC never modifies the factory bootloader,
> your calibration or the factory settings. The factory bootloader still accepts official updates,
> so installing the official firmware replaces OpenOSC completely.
> See [Going back to the stock firmware](#going-back-to-the-stock-firmware).

## Screenshots

Captured on a ZT703S running OpenOSC. The Bode screens replay a recorded twin-T sweep in the current interface.

<table>
  <tr>
    <td><img src=".github/images/scope.png" width="320" alt="Oscilloscope: CH1 and CH2 square waves at about 20 kHz and 40 kHz, with frequency and peak-to-peak readouts and the record memory label"></td>
    <td><img src=".github/images/multimeter-charge.png" width="320" alt="Multimeter: DC milliamps, signed charge in mAh beside the range, and MIN/MAX/AVG statistics"></td>
  </tr>
  <tr>
    <td align="center">Oscilloscope, two channels</td>
    <td align="center">Multimeter with charge counter</td>
  </tr>
  <tr>
    <td><img src=".github/images/bode.png" width="320" alt="Bode analyzer: recorded twin-T sweep with f1 and f2 cutoffs and the f0 notch marker"></td>
    <td><img src=".github/images/multimeter-range.png" width="320" alt="Multimeter: DC voltage on the 2.5 V range with bar graph notches aligned to the 0.5 V scale"></td>
  </tr>
  <tr>
    <td align="center">Bode plot (recorded sweep replay)</td>
    <td align="center">Multi