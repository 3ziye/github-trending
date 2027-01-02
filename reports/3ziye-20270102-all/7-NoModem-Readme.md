<div align="center">

# NoModem: 4G and 5G on a $5 ESP32-S3

### Need 4G in your project? Add a library, not a modem.

No modem chip. No SIM card. No extra hardware. Just an ESP32-S3.

![chip](https://img.shields.io/badge/chip-any_ESP32--S3-blue)
![framework](https://img.shields.io/badge/ESP--IDF-6.1.1-blue)
![licence](https://img.shields.io/badge/licence-AGPL--3.0-lightgrey)
[![sponsor](https://img.shields.io/badge/sponsor-%E2%9D%A4-ff69b4)](https://github.com/sponsors/jonathanmuller)

<img src="docs/img/devkitc-1.jpg" alt="ESP32-S3-DevKitC-1, a simple ESP32-S3 dev board" height="240">&nbsp;&nbsp;&nbsp;<img src="docs/img/s3-board.jpg" alt="Our development board, built around an ESP32-S3-WROOM-1U module" height="240">

<sub><b>Any ESP32-S3 should do.</b> Left: a plain dev kit (photo: Espressif). Right: our own board; its extra parts only helped debugging.</sub>

</div>

## The goal

**📦 4G as easy as Wi-Fi.** Your project needs to go online where there is no Wi-Fi? Add NoModem to your ESP-IDF project. Three calls,
then your sockets work as they always did:

```c
esp_netif_t *lte = lte_netif_create(&config);
lte_netif_set_sim_profile(hex, strlen(hex));    /* your SIM, as a file */
lte_netif_start(lte);                           /* online, and back online by itself */
```

**📡 One $5 chip for 3G, 4G and 5G, both ways.** An ESP32 can join a Wi-Fi network (**STA**) or be one (**AP**). NoModem brings the
same to mobile networks: the chip is a phone that joins the network, or the cell that phones join.

**This is real 4G, not a simulation.** The chip signs in to real base stations with a real mobile subscription, gets its IP address
from the operator and talks to the internet, with the same standard and the same encryption as your phone.

## Progress

**🎯 The target: 100 % in every column.** Then one $5 chip can sign in, go online, text and call on 3G, 4G and 5G, as the
phone and as the cell. This is where it stands today:

| | 3G phone | 3G cell | 4G phone | 4G cell | 5G phone | 5G cell | NB-IoT phone | NB-IoT cell | DECT phone | DECT cell |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Find the network** | 🟡 | ✅ | ✅ | ✅ | ✅ | ✅ | ⬜ | ✅ | 🟡 | 🟡 |
| **Sign in with a SIM** | 🟡 | ✅ | ✅ | ✅ | 🟡 | ✅ | ⬜ | ✅ | – | – |
| **Get data** | 🟡 | ✅ | ✅ | ✅ | 🟡 | ✅ | ⬜ | ✅ | 🟡 | 🟡 |
| **SMS (send, receive)** | 🟡 | ✅ | 🟡 | ✅ | 🟡 | ✅ | ⬜ | ✅ | – | – |
| **Phone call** | – | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ | – | – | – | – |
| **All features** | **0 %** | **67 %** | **85 %** | **79 %** | **14 %** | **80 %** | **0 %** | **91 %** | **0 %** | **0 %** |

✅ works with equipment we did not build · 🟡 partly, or only between our own boards · ⬜ not yet · – does not apply

**All features** counts the ✅ in a longer list of 15 (also encryption, IP address, 10 minutes on one link, coming back after a lost link and
more); 🟡 counts as nothing. What was measured is in the [roadmap](docs/roadmap.md). DECT NR+ so far works between two
of our own boards only: not proven against a device of another maker.

**Phone** (STA) = the chip joins a network. **Cell** (AP) = phones join the chip. [Help it reach 100 %](#help-it-reach-100-).

**NB-IoT** is the slow, narrow 4G for sensors: a SIM and an operator as on a phone, but only 200 kHz wide. **DECT NR+** is a 5G radio
without operator and SIM: the devices build their own network between 1880 and 1900 MHz. Approved DECT devices may use this band in Europe
without a licence. This board is not one: it sends in a lab build only, over a cable.

## How it works

1. **The radio:** the S3's Wi-Fi radio becomes a software-defined radio, based on
   [esp-sdr](https://github.com/ESPARGOS/esp-sdr). It reads the raw radio wave as numbers, and plays computed waves back out.
2. **The modem:** everything a modem chip does, in software on the two 240 MHz cores: signal processing, protocols, encryption.
   Parts come from [srsRAN](https://github.com/srsran/srsRAN_4G). The hard part is time: when a cell asks, the answer
   must leave exactly 4 ms later.
3. **The SIM:** a file instead of a card, a [SoftSIM](#the-sim-is-a-file-softsim).
4. **For your app:** a normal ESP-IDF network interface. Your sockets work as on Wi-Fi.

More in [How it works](docs/how-it-works.md).

## Try it in 5 minutes

The **cell scanner** shows the 4G and 5G cells around you. You need an ESP32-S3 and a USB cable, no SIM and no lab: it only
listens, and has no transmit code at all.

**1. Flash it** from Chrome or Edge on the [flash page](https://jonathanmuller.github.io/NoModem/), or
[build it](docs/getting-started.md#with-just-a-board-the-cell-scanner).

**2. Scan** (about a minute per band; the first scan on a new board takes longer):

```
lte> scan 1
   MHz   band  PCI  type  width   ports  signal (dB, relative)  SNR (dB)  details
  2140.0    1   37  FDD   10 MHz      2                  -47.8       9.6  PLMN 001/01 TAC 4321 cell 26113
  2145.0    1  211  FDD   10 MHz      2                  -55.2       4.1  no SIB1 (weak?)
```
<sub>(exampl