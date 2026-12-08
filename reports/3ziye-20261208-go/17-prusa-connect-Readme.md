<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/src/assets/logo/prusa-dark.svg">
    <img src="docs/src/assets/logo/prusa-light.svg" alt="Prusa" width="220">
  </picture>
</p>

<h1 align="center">Connect</h1>

<p align="center"><strong>Bring your own hardware. We bring the REST.</strong></p>

<div align="center">

[![CI](https://github.com/prusa3d/prusa-connect/actions/workflows/ci.yml/badge.svg)](https://github.com/prusa3d/prusa-connect/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/prusa3d/prusa-connect?include_prereleases&label=release)](https://github.com/prusa3d/prusa-connect/releases)
[![Go](https://img.shields.io/github/go-mod/go-version/prusa3d/prusa-connect?label=go)](go.mod)
[![Licence](https://img.shields.io/badge/licence-OCL%20v1.1%20%2B%20Micro%20%2B%20NoSaaS%20%2B%20SWAtt-orange)](LICENSE)

</div>

Prusa Connect is a server for your 3D printers that you run yourself. It is a
single Go binary with the web app inside, built for Linux, Windows, macOS and
the Raspberry Pi. Download it, start it on any computer you have, and open it
in a browser.

- No cloud. Your printers connect to your own server over your own network,
  and people sign in with accounts that live on that server.
- Your data stays with you. Accounts, printers, print history and print files
  are kept on the machine the server runs on.
- Not only Prusa. The driver for Prusa printers is built in. Drivers add
  printers of other makers, and anybody can write one.
- Open to your own tools. A REST API, live events and MQTT give other programs
  the same data the web app shows.

> [!WARNING]
> Prusa Connect is in public beta. The releases are 0.x pre-releases, and the
> configuration, the API and the extension SDK can still change from one
> release to the next. Back up your data before you update.

## What it does

- Your fleet on one screen: the state, temperatures and progress of every
  printer, live.
- Prints from the browser. Send a G-code file to a printer and start it, then
  pause, resume or stop the print.
- Accounts and permissions. People sign in with a password or through an
  OpenID Connect provider, and each person gets only the printers and actions
  you give them.
- Integrations: a REST API with its own reference, server-sent events, and
  event sinks for MQTT, AMQP, Kafka and webhooks.
- Extensions. Install them from the marketplace, or write your own against the
  SDK.
- From one printer to a farm: a Raspberry Pi from the Zero up, a NAS, a
  server, Docker or Kubernetes. The load test runs 400 simulated printers
  against one server.

The server reads the extension marketplace and checks for updates over the
internet. `core.marketplace.enabled: false` and `core.upgrade.enabled: false`
in `config.yaml` switch these off.

## Supported printers

Prusa Connect knows these Prusa printers:

| family | models |
| --- | --- |
| CORE One | CORE One, CORE One L, CORE One INDX, CORE One L INDX |
| MK4 | MK4, MK4S |
| MK3.9 and MK3.5 | MK3.9, MK3.9S, MK3.5, MK3.5S |
| XL | XL |
| MINI | MINI |

[Device models](docs/src/content/docs/device-models.md) lists every model the
server carries, and
[the firmware support matrix](docs/src/content/docs/prusa-command-architecture.md)
says which commands each model accepts, and from which firmware version.

### Printers of other makers

Prusa Connect is not tied to one vendor. The server talks to a printer through
a driver, and the SDK in [`sdk/connectorapi`](sdk/connectorapi) is the contract
every driver implements. The Prusa driver and a driver from the community pass
the same conformance suite, so a driver for another maker works like the Prusa
one.

[`examples/adapters/moonraker`](examples/adapters/moonraker) is an example
driver for Klipper printers that run Moonraker.
[Write a driver](docs/src/content/docs/writing-a-driver.md) takes you from an
empty directory to a driver that passes the suite. `make scaffold-driver`
writes the first files for you.

## Quick start

### Download a release

1. Open [Releases](https://github.com/prusa3d/prusa-connect/releases) and
   download the file for your machine. There are files for Linux, the
   Raspberry Pi, Windows and macOS.
2. Start it. On Linux and macOS, run `chmod +x` on the file first.
3. Open `http://<this computer>:8080/` in a browser and answer the questions
   of the setup wizard.

[Install from a release](docs/src/content/docs/install-from-a-release.md)
says which file you need, how to check it, and how to run it as a service.

### Run it in Docker

```bash
docker compose -f docker-compose.local.yml up -d prusa-connect
```

Then open `http://localhost:8080/`. [Container deployment](docs/src/content/docs/container.md)
covers the image, its ports, the writable paths and the health checks.

### Try it with no printer

```bash
make demo
```

The demo builds the server and connects a fleet of simulated printers to it.
When the printers have arrived, it prints the ad