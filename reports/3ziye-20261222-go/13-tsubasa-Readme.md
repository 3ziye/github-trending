<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.png">
    <img src="docs/logo.png" alt="tsubasa" height="130">
  </picture>
</p>

**English** | [日本語](README.ja.md)

# tsubasa

**A UDP tunnel for bad network paths.** tsubasa carries traffic between two
machines you run, across links that lose packets, reorder them, drop packets
of certain sizes, or block UDP altogether, and keeps it moving where an
ordinary tunnel stalls. It carries one application's UDP (a WireGuard peer, a
game, a QUIC service) or, as a VPN, all of a machine's IP traffic.

Looking for a VPN client for your computer rather than these building blocks?
**[yamabiko](https://github.com/AFK-in-RL/yamabiko)** is built on tsubasa and adds a network
adapter, split routing and a desktop panel.

Source-available under the [PolyForm Noncommercial License](LICENSE): free for
any noncommercial use. It is a release candidate, and its handshake has had no
review from outside (see *Limits*).

## Why

On a long international path, losing 5 to 20 % of packets is common, and it
hurts more than the number suggests. TCP takes every loss as a sign of
congestion and slows down, so at a few percent loss a download crawls however
fast the line is. A UDP tunnel does not slow down, but what it loses stays
lost, and asking for it again costs a round trip that a call or a game does
not have.

tsubasa does not wait for retransmissions. It sends a little extra so that
the far end can rebuild what was lost, spreads a session over several routes
and keeps to those that lose least, and puts packets back in order before
handing them on. Measured on a real international path that was losing a
fifth of its packets:

| | without | with |
|---|---|---|
| packets lost, echo test at 200 packets a second | 21.3 % | 0.033 % |
| TCP download inside the tunnel | ≈ 11 Mbit/s | ≈ 105 Mbit/s |

The first row compares one route without error correction against eight
routes with it; the second compares the tunnel without and with error
correction. The single route in that test was a poor one, and routes change:
three quarters of an hour later, to the same server, one route lost 7.2 % and
four lost 3.4 %. How each number was measured is in
[How it works](docs/how-it-works.md).

## Against WireGuard, on a path you can build

`tools/lossbench/lossbench.sh` makes a lossy long path on one Linux machine
(three network namespaces and netem: 100 Mbit/s, 120 ms round trip, random
loss each way) and runs the same downloads and the same UDP stream over it
through WireGuard and through tsubasa. A download cut off after 15 s, in
Mbit/s, and the bytes the sender put on the wire for each byte delivered:

| loss each way | no tunnel | WireGuard, TCP cubic | WireGuard, TCP BBR | `tsubasa-tun`, TCP BBR | tsubasa, TCP as streams |
|---|---|---|---|---|---|
| 0 % | 89.7 ×1.02 | 85.9 ×1.11 | 83.1 ×1.10 | 81.9 ×1.13 | 89.5 ×1.05 |
| 1 % | 1.5 ×1.04 | 1.5 ×1.11 | 63.6 ×1.12 | 67.3 ×1.32 | 88.2 ×1.08 |
| 5 % | 1.1 ×1.07 | 0.5 ×1.15 | 43.4 ×1.18 | 61.6 ×1.53 | 86.5 ×1.15 |
| 10 % | 0.4 ×1.14 | 0.2 ×1.28 | 22.1 ×1.25 | 56.7 ×1.73 | 86.6 ×1.22 |
| 20 % | 0.2 ×1.27 | 0.1 ×1.44 | 0.8 ×1.40 | 53.3 ×2.12 | 84.8 ×1.42 |
| 30 % | 0.1 ×1.42 | 0.0 | 0.4 ×1.60 | 51.2 ×2.37 | 83.0 ×1.65 |
| 40 % | 0.0 | 0.0 | 0.1 ×2.24 | 33.6 ×2.54 | 81.7 ×1.96 |

On a path that loses nothing the tunnels are within a few percent of each
other: error correction there is one repair to a hundred packets of a full
stream, which is what keeps the odd lost packet from the TCP inside, and none
of a thin one. Where the path loses, WireGuard with BBR is the fair comparison
for a bulk transfer (it varies from run to run: at 20 % loss it has read from
0.8 to 15). With cubic inside it, `tsubasa-tun` gave 83.1, 63.6, 16.2, 7.5,
17.0, 4.1 and 1.8: a TCP inside the tunnel still slows at what loss is left
and at packets that come late, which is what streams are for. What is not a bulk
transfer differs more:

- **A 64 kB response** took 127 to 134 ms as a stream at every loss, and from
  480 ms to the 30 s it was given over TCP, with WireGuard or with no tunnel.
- **A UDP stream** of 200 packets a second lost 0.7, 5.2, 9.5, 18.2, 30.1 and
  40.5 % through WireGuard at 1 to 40 % loss, and none through `tsubasa-tun`
  at any of them. On the clean path that costs what WireGuard does, 1.2 bytes
  on the wire for each byte carried. On a path that loses it has a price: 1.7
  at 1 % loss, 2.3 at 5 %, 3.4 at 20 % and 4.9 at 40 %. A thin stream pays
  more for its repairs than a full one, because a group of packets is closed
  early so that its repairs come in time.

These are one run of 1.0.0-rc.3, on a machine of two processors that ran
both ends. 1.0.0-rc.2.5 on the same path, in two runs, did about as well
through `tsubasa-tun` and less well as streams where the loss is heavy: 73.3
and 78.8 at 10 %, 60.3 and 65.0 at 20 %, 32.6 and 43.4 at 30 %, 17.6 and
39.6 at 40 %. Run it on yours:

```sh
sudo tools/lossbenc