# Rackward

[![ci](https://github.com/Bestbow35/rackward/actions/workflows/ci.yml/badge.svg)](https://github.com/Bestbow35/rackward/actions/workflows/ci.yml)
[![License: AGPL v3](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](LICENSE)

> Keeps watch over your rack, and charts every port in it.

[![Join the Rackward chat on Telegram](https://img.shields.io/badge/Telegram-join%20the%20chat-26a5e4?logo=telegram&logoColor=white)](https://t.me/+BjS_6yiBFb45Yjhh)
&nbsp;Questions, problems and ideas are welcome.

Self-hosted homelab discovery. Rackward reads your router, switches, access points, hypervisors and NAS
through their own read-only APIs, draws the physical topology down to the switch port, records
every change, checks every service it finds, watches disks, backups and updates, and sends one alert per
root cause when something breaks. Its **Home** page is a start page for the whole lab: every web app it found, with live
numbers from 193 apps' widgets, arranged by dragging and set up in the browser.

One Go binary with the web UI built in. It installs natively under systemd, on any Linux host or in a
Proxmox LXC, or runs as a [container](#with-docker).

[Download the latest release](https://github.com/Bestbow35/rackward/releases/latest), or see [Install](#install).

![The map with a switch open: its cables and its way to the router lit up, what runs on the server, the NAS's pools, and the switch's live front panel](docs/screenshots/map.png)

## Try it in one command

```sh
make build && ./rackward serve --demo        # or: ./rackward --demo
```

Then open <http://127.0.0.1:8080>. The demo runs a **built-in fake lab** (a gateway, four switches and a 10G
aggregation switch, three Wi-Fi access points, a Proxmox host with 23 guests running a typical self-hosted stack, a
12-disk NAS, a UPS, cameras and 25 clients) through the real pipeline. It needs no configuration and no login, and it contacts nothing on your network. A
15-minute script repeats so there's always something to watch: a web app fails and recovers, a VM
starts and stops, a NAS disk drops out of its pool, and a switch loses power. The database is a
temporary one, deleted on exit (`-data DIR` keeps it, `-listen ADDR` changes the address).

## What it does

**Home, your start page**

| | |
|---|---|
| **Every app, found** | Each web app Rackward finds gets a card with its icon, status, response time and uptime, its full address and the VM or container it runs in. Groups, tabs, bookmarks and Favorites; typing anywhere searches. |
| **Widgets** | Live numbers on the cards from [193 apps](docs/widgets.md), most of them ported from Homepage: Pi-hole's blocked queries, Sonarr's queue, Proxmox's guests, qBittorrent's speeds… Set up in the browser, and they can reuse a source you already added. Every widget only reads. An info strip on top holds a greeting, the time, search, the host's resources and the weather. |
| **Problems at a glance** | A full disk, a failing container or Radarr's own warning shows on that app's card, with no alerts to set up, next to its disk space, last backup and waiting update. |
| **Cards of your own** | The weather, a calendar, a clock, a note, a feed, a camera or your network at a glance. |
| **Arrange it live** | Drag cards, groups, bookmarks and info items where you want them, with a mouse or a finger, and widen a card by its corner. Every change shows as you make it and saves by itself, with Undo; something new is added as soon as it's complete, even if you just click away. Cards can have their own colour, and a built-in wallpaper or an image of your own can sit behind the whole app. |
| **A layout per screen** | Named layouts for a wall tablet or a phone, a proposed arrangement you see before it is applied, the last 20 versions to go back to, and a file to share your layout that holds no addresses, names or keys. |
| **Coming from Homepage** | Import your Homepage `settings.yaml`, `services.yaml`, `bookmarks.yaml` and `widgets.yaml`, see the plan first, and export back. Docker containers' `homepage.*` labels are offered as suggestions on their cards. |

![Home with a background image, frosted cards, live widgets and the info strip](docs/screenshots/home.png)

**Find and map**

| | |
|---|---|
| **Topology** | Merges what every source sees (LLDP, LACP, MAC tables) into one device per real thing and one link per cable, each with its evidence and a confidence. Bonds, LAGs, guests on hosts, clients behind unmanaged switches. |
| **Map** | Drag devices and they snap into line (press **Select**, or Shift-drag a box, to move or line up several at once; an access point can keep its Wi-Fi devices as a Wi-Fi group, so devices that join or roam there fall into place); point at a cable to see both ports, or click it for its VLANs and how it was found. Step through what is down, see what would go down with a device, or follow a VLAN. Undo any move. More than 8 clients on one switch fold into one card. Routers and switches a