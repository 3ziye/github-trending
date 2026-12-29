<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/cover-dark.png">
    <img src="docs/cover.png" alt="tsubasa: つばさ、つなぐ！ (Tsubasa, tsunagu!)" width="100%">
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

> [!IMPORTANT]
> **For speed, TCP has to go as streams, and that takes two things at once:
> [yamabiko](https://github.com/AFK-in-RL/yamabiko) at your end, and `tsubasa-tun` started
> with `-streams` at the server.** With one of the two missing everything
> still works, but TCP goes packet by packet: the log then says
> `PACKET MODE, NOT STREAMS`, in red (not in releases up to 310.29). Of
> 100 Mbit/s, with 5 % of the packets lost, a download gets 10 to 64 that way,
> by the kind of TCP the far side sends with, and 88 as streams.
> [When it is slow](docs/setups.md#when-it-is-slow) says how to tell which you
> have.

Source-available under the [PolyForm Noncommercial License](LICENSE): free for
any noncommercial use. Its handshake has had no review from outside (see
*Limits*).

## Why

On a long international path, losing 5 to 20 % of packets is common, and it
hurts more than the number suggests. TCP takes every loss as a sign of
congestion and slows down, so at a few percent loss a download crawls however
fast the line is. A UDP tunnel does not slow down, but what it loses stays
lost, and asking for it again costs a round trip that a call or a game does
not have.

tsubasa does not wait for retransmissions. It sends a little extra so that
the far end can rebuild what was lost, spreads a session over several routes
and sends by those that serve it best, and puts packets back in order before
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
| 0 % | 89.7 ×1.02 | 85.9 ×1.11 | 83.0 ×1.10 | 81.9 ×1.13 | 89.8 ×1.05 |
| 1 % | 1.6 ×1.04 | 1.0 ×1.11 | 62.8 ×1.12 | 71.4 ×1.27 | 88.3 ×1.08 |
| 5 % | 0.5 ×1.10 | 0.5 ×1.15 | 43.7 ×1.17 | 64.4 ×1.48 | 87.8 ×1.15 |
| 10 % | 0.3 ×1.18 | 0.2 ×1.23 | 27.2 ×1.25 | 60.5 ×1.67 | 86.8 ×1.23 |
| 20 % | 0.1 ×1.33 | 0.1 ×1.40 | 7.8 ×1.40 | 55.5 ×2.04 | 84.7 ×1.42 |
| 30 % | 0.1 ×1.51 | 0.0 | 0.4 ×1.60 | 53.0 ×2.31 | 82.4 ×1.63 |
| 40 % | 0.0 | 0.0 | 0.1 ×1.96 | 32.6 ×2.49 | 80.0 ×1.91 |

On a path that loses nothing the tunnels are within a few percent of each
other: error correction there is one repair to a hundred packets of a full
stream, which is what keeps the odd lost packet from the TCP inside, and none
of a thin one. Where the path loses, WireGuard with BBR is the fair comparison
for a bulk transfer (it varies from run to run: 34.9 and 19.5 at 10 % loss).
With cubic inside it, `tsubasa-tun` gave 83.8, 48.2, 9.8, 8.2, 14.4, 28.0 and
6.5: a TCP inside the tunnel still slows at what loss is left and at packets
that come late, which is what streams are for. What is not a bulk transfer
differs more:

- **A 64 kB response** took 126 to 129 ms as a stream at every loss, and from
  480 ms to the 30 s it was given over TCP, with WireGuard or with no tunnel.
- **A UDP stream** of 200 packets a second lost 1.0, 4.9, 10, 21, 30 and 39 %
  through WireGuard at 1 to 40 % loss. Through `tsubasa-tun` it lost none, but
  for one run of the fourteen, 7 % at 30 % loss, which 24 more at that loss did
  not s