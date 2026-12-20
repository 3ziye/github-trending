# Keystone

**A free, virtual AI Key and AI Port for UniFi Protect.**

**[Website](https://keystone.armstr.ng)** · **[Docs](https://keystone.armstr.ng/docs/)** · [Dashboard demo](https://keystone.armstr.ng/demo/) · [Install](#install) · [Which camera gets what](https://keystone.armstr.ng/docs/cameras/#ai-key-or-ai-port) · [Turn on features](https://keystone.armstr.ng/docs/after-adoption/) · [Hardware](https://keystone.armstr.ng/docs/hardware/sizing/) · [FAQ](https://keystone.armstr.ng/#faq) · By [Colin Armstrong](https://armstr.ng)

[![Latest Keystone release](https://img.shields.io/github/v/release/seeARMS/keystone)](https://github.com/seeARMS/keystone/releases/latest)
[![CI status on main](https://github.com/seeARMS/keystone/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/seeARMS/keystone/actions/workflows/ci.yml?query=branch%3Amain)
[![Apache 2.0 license](https://img.shields.io/badge/License-Apache_2.0-blue)](LICENSE)
[![Support Keystone](https://img.shields.io/badge/Support-Keystone-ea4aaa?logo=githubsponsors&logoColor=white)](https://keystone.armstr.ng/support/)

UniFi Protect's best AI features — plain-English search, detailed event descriptions, face and license plate recognition, and smart detections on third-party cameras — normally require Ubiquiti's AI Key ($799) and AI Port ($199 for up to three HD cameras). **Keystone** is free software that takes their place: run it on a computer you already own, and open models do the same jobs on your own network.

Protect adopts Keystone in **UniFi Protect → UniFi Devices** as a virtual AI Key (and optionally a virtual AI Port), just like real Ubiquiti hardware. No database hacks, no patched Protect files, and no cloud subscriptions.

**Works with both UniFi and third-party cameras.** UniFi cameras with smart detections (G4 and newer) get plain-English search and event descriptions, and G4/G5 cameras also get face and license plate recognition. Third-party ONVIF cameras (Reolink, Amcrest, or Nest through Scrypted) and older UniFi cameras without smart detections pair with the optional virtual AI Port to get all of that plus Protect's smart detections.

> Built by [Colin Armstrong](https://armstr.ng) (seeARMS on GitHub). Unofficial community project; not affiliated with or endorsed by Ubiquiti Inc. No vendor firmware, proprietary binaries, or vendor model weights are included. Tested on **UniFi Protect 7.3.74, 7.4.112, and 7.4.114**.

![UniFi Protect showing Keystone adopted as a virtual AI Key and AI Port](docs/images/protect-devices.png)

## What you get

These defaults describe the sample `config.yaml`. The guided installers prompt for feature choices, and the [Home Assistant OS app](https://keystone.armstr.ng/docs/install/home-assistant/#feature-switches) has its own defaults.

- **Plain-English & photo search (Find Anything)** — *on by default*
  Type *"red Tesla today"* or *"person with a backpack last hour"* — or upload a reference photo — right in Protect's native search bar. Works locally on CPU with no extra setup.

- **Event descriptions** — *needs a vision model (Ollama or API)*
  Turn vague *"Vehicle detected"* alerts into sentences like *"White sedan driving past on the driveway"* or *"UPS driver carrying a cardboard box to the front porch."* Checks multiple moments in each clip so passing cars aren't called parked, shares recent context across cameras, and supports one-click summaries on any event.

- **Smart detections on third-party cameras (virtual AI Port)** — *off by default*
  Pair up to **10 HD** ONVIF cameras (Reolink, Amcrest, or Nest via Scrypted) to get native person, vehicle, animal, package, and audio detections, plus custom zones, line crossing, and loitering — all inside Protect.

- **Face recognition & Enhance Face** — *off by default*
  Recognize people on G4, G5, and paired third-party cameras directly in Protect's **Faces**, optionally use household names in captions (*"Alex walks up to the front door"*), and sharpen blurry face crops with **Enhance Face**. Unknown people stay unnamed.

- **License plate recognition** — *off by default*
  Read plates locally on G4, G5, and paired third-party cameras and file them under Protect's **Known Vehicles**. Optionally map plates in `config.yaml` so captions say *"Alice's sedan pulls into the driveway."*

- **Speech transcripts & smart audio** — *off by default*
  Transcribe what was said on audio-capable cameras into Protect's event timeline (speech-to-text, *not* spoken narration of descriptions). Paired third-party cameras also support all 9 Protect Smart Audio alarms (speech, barking, baby crying, smoke/CO alarms, sirens, burglar/car alarms, car horns, and glass break).

- **Native Protect filters, alarms & Home Assistant**
  Descriptions automatically map to Protect's built-in tags (`tesla`, `ups`, `dog`, `backpack`, `red`, …) so Protect filters and automations work out of the box. Optional webhooks and MQTT send descriptions to Home Assistant or nt