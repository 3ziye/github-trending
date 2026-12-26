<div align="center">

# NoModem: LTE on a $5 ESP32-S3

**No modem chip. No SIM card. A real mobile network and real data.**

![chip](https://img.shields.io/badge/chip-any_ESP32--S3-blue)
![framework](https://img.shields.io/badge/ESP--IDF-6.1.1-blue)
![10 MHz](https://img.shields.io/badge/10_MHz-working-brightgreen)
![20 MHz](https://img.shields.io/badge/20_MHz-experimental-orange)
![licence](https://img.shields.io/badge/licence-AGPL--3.0-lightgrey)

<img src="docs/img/devkitc-1.jpg" alt="ESP32-S3-DevKitC-1, a simple ESP32-S3 dev board" height="260">&nbsp;&nbsp;&nbsp;<img src="docs/img/s3-board.jpg" alt="Our development board, built around an ESP32-S3-WROOM-1U module" height="260">

<sub><b>Any ESP32-S3 should do.</b> Left: a plain dev kit (photo: Espressif). Right: our own board, built around an
ESP32-S3-WROOM-1U;<br>its extra parts only helped debugging. Tried another board? [Tell us](../../issues/new?template=board-report.yml).</sub>

</div>

## Progress

**4G works in our lab, as a phone and as a small cell. 5G has started. 3G has not.**

**Phone** = the S3 joins a cell. **Cell** = phones join the S3.

✅ works · 🟡 partly · ❌ tried, very hard · ⬜ not tried yet · – not possible, or does not apply

| | 4G phone | 4G cell | 5G phone | 5G cell | 3G phone | 3G cell |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **Done** | **9 of 14** | **9 of 15** | **0 of 15** | **0 of 16** | **0 of 12** | **0 of 13** |
| Find the cell / be found | ✅ | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| Read / send the cell's settings | ✅ | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| Sign in with a SIM | ✅ | ✅ | ❌ | ⬜ | ⬜ | ⬜ |
| Encryption | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| IP address | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| Ping and DNS | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| Internet (UDP, TCP) | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| SMS | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Phone calls | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Comes back after a lost link | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| Stable for 10 minutes | 🟡 | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| 10 MHz wide | ✅ | ✅ | ⬜ | ⬜ | – | – |
| 20 MHz wide | 🟡 | ⬜ | ⬜ | ⬜ | – | – |
| 30 MHz wide | – | – | ⬜ | ⬜ | – | – |
| S3 phone on S3 cell | 🟡 | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| Several phones at once | – | 🟡 | – | ⬜ | – | ⬜ |

**All green = done.** Phone and cell transmit, so they are tested over cables in a shielded lab only ([why](#connect-to-a-real-network-lab)).

<details>
<summary>What is behind the 🟡, ❌ and – marks</summary>

- **5G, find and read (🟡):** in the scanner only. It finds cells and reads the first basic block (MIB).
- **5G, sign in (❌):** worked out on paper and in timing measurements. The chip needs 6.5 ms, about 4.5 ms are allowed. Nothing was ever transmitted.
- **4G phone, stable for 10 minutes (🟡):** only with a special lab build of the cell.
- **4G phone, 20 MHz (🟡):** about 85 % of tries get a connection.
- **S3 phone on S3 cell (🟡):** only with a special lab build.
- **Several phones (🟡):** two tried in the lab, requests get lost. Not in the published code.
- **4G cell:** tested with one Android phone. The cell itself answers ping and DNS; it does not pass on internet traffic yet.
- **4G phone, 10 MHz:** some marks come from the first public version. Its new code has so far run only on our own test cell.
- **Widths (–):** 4G has no 30 MHz cells. 3G cells are always 5 MHz wide.

</details>

### Bands

The S3's radio is made for 2.4 GHz Wi-Fi. It reaches about **1840 to 2780 MHz**. The scanner only listens, so it needs one direction in that range. A phone or a cell needs both.

| 4G band | Scanner | Phone | Cell | Why |
|---|:---:|:---:|:---:|---|
| **1** | ✅ | ✅ | ✅ | Both directions in reach |
| **7** | ✅ | 🟡 | ⬜ | In reach. Phone: 20 MHz wide cells only |
| 2, 23, 25, 30, 65 | ⬜ | ⬜ | ⬜ | In reach, not tried yet |
| 33 to 41 | ⬜ | ⬜ | ⬜ | In reach, but both directions share one frequency (TDD): not written yet |
| 3 | 🟡 | – | – | Phone to cell is too low (1710-1785 MHz). Scanner: only above 1840 MHz |
| 4, 66, 70 | ⬜ | – | – | Phone to cell is too low (1695-1780 MHz) |
| 5, 8, 12, 13, 20, 28, 71 | – | – | – | Too low (below 1000 MHz) |
| 42, 43, 48 | – | – | – | Too high (3400 MHz and up) |

**5G, scanner only:** tested on n1. It also searches n3 (part), n7, n25, n30, n34, n38 to n41, n66 and n70. The common n78 (3300-3800 MHz) is too high and n28 (below 1000 MHz) too low.

<details>
<summary>Exact frequencies</summary>

| 4G band | Cell to phone (MHz) | Phone to cell (MHz) |
|---|---|---|
| 1 | 2110-2170 | 1920-1980 |
| 2 | 1930-1990 | 1850-1910 |
| 3 | 1805-1880 | 1710-1785 |
| 4 | 2110-2155 | 1710-1755 |
| 7 | 2620-2690 | 2500-2570 |
| 23 | 2180-2200 | 2000-2020 |
| 25 | 1930-1995 | 1850-1915 |
| 30 | 2350-2360 | 2305-2315 |
| 65 | 2110-2200 | 1920-2010 |
| 66 | 2110-2200 | 1710-1780 |
| 70 | 1995-2020 | 1695-1710 |
| 38 | 2570-2620 | the same |
| 39 | 1880-1920 | the same |
| 40 | 2300-2400 | the same |
| 41 | 2496-2690 | the same |

</details>

## In one minute

An ESP32-S3 normally does Wi-Fi and Bluetooth. This project turns its radio into a **4G LTE phone**:

1. **The radio:** the S3's W