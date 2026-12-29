<p align="center">
  <img src="docs/assets/goandbypasscloudflare-banner.png" alt="GoAndBypassCloudflare banner" width="100%">
</p>

<h1 align="center">GoAndBypassCloudflare</h1>

GoAndBypassCloudflare is a drop-in replacement for [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) and includes the mirroring API from [CloudflareBypassForScraping](https://github.com/sarperavci/CloudflareBypassForScraping). It solves Cloudflare challenges in a reused pool of Camoufox browsers (with an optional Chromium override) and exposes everything through an HTTP API and an importable Go package.

**Contents:** [Features](#features) · [Benchmarks](#benchmarks) · [Quick start](#quick-start) · [API compatibility](#api-compatibility) · [Go package](#go-package) · [Configuration](#configuration) · [Docs](#documentation)

## Features

- **FlareSolverr-compatible API** — `GET /` and `POST /v1` with sessions, `request.get`, `request.post`, cookies, proxies, screenshots, media blocking, timeouts and matching response/error shapes.
- **CloudflareBypassForScraping-compatible routes** — `/cookies`, `/html`, `/fetch`, `/turnstile`, `/browsers`, `/cache/stats` and `/cache/clear`.
- **Request mirroring** — forward any path and HTTP method with `x-hostname`; cookies come from the cleared browser session and the request uses a browser-matched TLS/HTTP2/HTTP3 fingerprint via httpcloak.
- **Fast repeats** — cached clearance cookies, bounded response cache and an HTTP fast path; parked browsers are suspended while idle so repeat requests stay in milliseconds and idle CPU stays near zero.
- **Reused browser pool** — Camoufox is the default engine. Each request gets an isolated browser context, so concurrent requests and per-request proxies work without restarting the browser. Chromium is available as an explicit override.
- **Operational controls** — public `/health`, optional `x-auth-token` authentication, minimal human-readable logs with tagged events and secret redaction, OpenAPI/Swagger docs, Docker/Compose and a standalone Go package.
- **Persistent request dashboard** — a built-in Go TUI that tails privacy-safe request history live, with navigable panels, vim/arrow keys, range filters, pause/refresh, and a persistent Docker named volume.

## Benchmarks

Same `/v1` `request.get` workload against TRAWL, FlareSolverr and Byparr on three Cloudflare-protected pages: two rounds, one first request and two repeats per page per round, warm browser, cleared target cache and a 30s timeout. Measured **2026-12-28**.

| Tool | Verified | Best first | Best repeat | Default CPU (all / matched) | Peak working RAM | Idle CPU | Idle working RAM |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **GoAndBypassCloudflare** | 18/18 | **4.3–6.2s** | **28–42ms** | **38.3s / 38.3s** | **756 MiB** | 0.07% | 355 MiB |
| TRAWL economy (v2.0.1) | 18/18 | 5.6–9.0s | 402ms–761ms | 59.2s / 59.2s | 1097 MiB | 2.64% | 512 MiB |
| FlareSolverr (v3.5.2) | 18/18 | 11.9–12.7s | 11.9–12.6s | 245.1s / 245.1s | 907 MiB | **0.01%** | 40 MiB* |
| Byparr (v3.1.1) | 18/18 | 7.1–9.5s | 6.8–13.4s | 292.6s / 292.6s | 1231 MiB | 0.25% | 104 MiB* |

Compared images: TRAWL `ghcr.io/germondai/trawl:2.0.1`, FlareSolverr `ghcr.io/flaresolverr/flaresolverr:v3.5.2`, Byparr `ghcr.io/thephaseless/byparr:v3.1.1`, pinned by digest for reproducible runs.

Best values are verified minima from the recorded sample. Idle resources were sampled for 10s after each fresh container became ready and any resident browser pool was warm, before target traffic. GoAndBypassCloudflare parks its browser pool while idle. TRAWL totals include Redis. \*FlareSolverr starts its browser lazily on the first request and Byparr launches one per request, so their idle figures cover only the API process.

[Full results, medians and per-site timings](benchmarks/RESULTS.md) · [Method and reproduction](benchmarks/README.md) · [Numeric data](benchmarks/results/latest.json). Results vary by site, IP, host load and challenge.

## Quick start

### Docker (prebuilt image)

```bash
docker run -d --name goandbypasscloudflare \
  -p 8191:8191 --shm-size=2g \
  -v goandbypasscloudflare_data:/data \
  ghcr.io/athuld/goandbypasscloudflare:latest
curl http://localhost:8191/health
```

### Docker Compose

```bash
git clone https://github.com/athuld/GoAndBypassCloudflare.git
cd GoAndBypassCloudflare
docker compose up -d
curl http://localhost:8191/health
```

Compose builds the local source tree automatically (`pull_policy: build`), so the container includes the matching CLI and `dashboard` subcommand. Use `docker compose up -d --build` to force a rebuild after code changes. Images are also published to GitHub Container Registry for `linux/amd64` and `linux/arm64` from version tags: `:latest`, `:3.0.0`, `:3.0`, `:3` and `:sha-<short-sha>`; `docker run` can use those prebuilt images directly. Docker Desktop on macOS and Windows runs these same Linux images. The image bundles Camoufox, keeps its Linux font groups and only th