<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/logo-dark.svg">
    <img src="docs/brand/logo-light.svg" alt="ARTEX-CC" width="420">
  </picture>
</h1>

<div align="center">

**Use your Claude subscription to run pentests. No API key needed.**

[![CI](https://github.com/SREsAreHumanToo/ARTEX-CC/actions/workflows/ci.yml/badge.svg)](https://github.com/SREsAreHumanToo/ARTEX-CC/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/SREsAreHumanToo/ARTEX-CC?logo=github)](https://github.com/SREsAreHumanToo/ARTEX-CC/releases)
[![codecov](https://codecov.io/gh/SREsAreHumanToo/ARTEX-CC/graph/badge.svg)](https://codecov.io/gh/SREsAreHumanToo/ARTEX-CC)
[![Go Reference](https://pkg.go.dev/badge/github.com/SREsAreHumanToo/ARTEX-CC.svg)](https://pkg.go.dev/github.com/SREsAreHumanToo/ARTEX-CC)
[![Go 1.26+](https://img.shields.io/badge/go-1.26%2B-00ADD8?logo=go&logoColor=white)](https://go.dev/dl/)
[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/SREsAreHumanToo/ARTEX-CC?style=flat&logo=github)](https://github.com/SREsAreHumanToo/ARTEX-CC/stargazers)

</div>

ARTEX is an autonomous penetration testing platform that exposes [upstream ARTEX](https://github.com/BaaRai/ARTEX)'s pentest model as MCP tools Claude Code calls through your existing Claude subscription. Asset graph, exploration tracking, finding management, coverage recording, traffic capture, and report generation, exposed as 71 MCP tools. No separate LLM API key, no token budget, no agent loop of its own.

You bring the brain. ARTEX brings the hands.

<p align="center">
  <strong><a href="https://artex-cc.com">Documentation</a></strong> ·
  <strong><a href="https://artex-cc.com/demo/">Live demo</a></strong> ·
  <strong><a href="https://artex-cc.com/docs/getting-started/">Getting started</a></strong>
</p>

<p align="center">
  <img src="docs/web-demo.gif" alt="ARTEX-CC web UI walkthrough: dashboard, exploration graph, findings, traffic, coverage, report" width="860">
</p>

> **Authorized use only.** This is an offensive security tool, for penetration
> testing, red teaming, CTFs and lab work. Use it only against systems you own
> or have explicit permission to test.

## How it works

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/architecture-dark.svg">
    <img src="docs/architecture-light.svg" alt="Claude Code sessions call ARTEX-CC over MCP; their shell tools reach the target through the ARTEX recording proxy; ARTEX keeps engagement state in PostgreSQL" width="860">
  </picture>
</div>

Claude Code decides what to test, what tools to call, and in what order. ARTEX executes the calls: inserting assets, tracking the exploration graph, recording findings and credentials, logging coverage, and capturing HTTP traffic through its built-in recording proxy. The exploration graph keeps Claude oriented across long engagements, so a session you stop today resumes tomorrow with `graph_overview`.

```
$ claude
> Pentest example.com, starting with reconnaissance.

Claude calls: graph_overview → set_goals → insert_assets (domain: example.com)
         → add_intent (enumerate subdomains) → record_fact (found: api.example.com)
         → insert_assets (subdomain: api.example.com, service: https/443)
         → add_intent (test api.example.com for auth bypass)
         → traffic_hosts → traffic_search (host: api.example.com)
         → traffic_get (inspect the auth request)
         → traffic_replay (replay with modified auth header)
         → record_coverage (api /admin, idor, no_issue_found)
         → report_finding (severity: high, broken access control on /api/v2/users)
         → prove_goal (evidence: finding #1) → generate_report
```

### Eval: HTB Forest (blind, no writeups)

ARTEX + Claude Opus 5.5 against [Forest](https://app.hackthebox.com/machines/Forest), a classic Active Directory box, with no web searches, writeups or hints. AS-REP roast to a foothold, then Exchange Windows Permissions to DCSync and Domain Admin. Both flags in ~8 minutes, with cleanup afterwards. Full walkthrough: [artex-cc.com/evals/htb-forest](https://artex-cc.com/evals/htb-forest/).

## Web UI

`artex-cc serve --web` adds a dashboard on the same port as the MCP endpoint: the exploration graph, findings with their bound traffic, coverage, credentials, and a printable report, updated live. See [Web UI](https://artex-cc.com/docs/web-ui/).

| Exploration graph | Findings |
| :---: | :---: |
| ![Exploration graph](docs/screenshots/graph.png) | ![Findings with traffic evidence](docs/screenshots/finding-detail.png) |

| Traffic (recording proxy) | Coverage matrix |
| :---: | :---: |
| ![Traffic](docs/screenshots/traffic.png) | ![Coverage](docs/screenshots/coverage.png) |

<sub>Screenshots use a seeded demo engagement against reserved `*.example` names and documentation IP ranges.</sub>

##