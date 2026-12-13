# Agentic Attack Detections

[![validate](https://github.com/ThreatDefence/agentic-attack-detections/actions/workflows/validate.yml/badge.svg)](https://github.com/ThreatDefence/agentic-attack-detections/actions/workflows/validate.yml)
[![release](https://img.shields.io/github/v/release/ThreatDefence/agentic-attack-detections)](https://github.com/ThreatDefence/agentic-attack-detections/releases)
[![license](https://img.shields.io/github/license/ThreatDefence/agentic-attack-detections)](LICENSE)

Open-source detection rules, hunting queries, indicators and randomized cloud decoys for security teams. They cover agentic attack frameworks: tools that hand an intrusion to AI agents, which plan, run real attack tools and keep going until they reach a goal. The decoys are bait for Entra ID, Microsoft 365, Azure and AWS that an attacking agent takes and a person has no reason to touch, randomized so every install plants its own set, each with an alert rule.

Free to use under the MIT license. Fixes, false-positive reports and new indicators are welcome.

## What is here

- **Framework folders.** ARTEX and its AntiFox fork, Cairn, PentAGI, HexStrike, CyberStrikeAI, Strix, Hermes Agent, Agent Zero, RedAmon, Xalgorix, Pentest Swarm AI, Decepticon, Shannon, PentestGPT, Cyber-AutoAgent, CAI, HackSynth, VulnBot, AutoPT, PentestAgent (the paper's and GH05TCREW's), Dark Moon, NyxStrike, sapper-v2, NeuroSploit, Vigilo, Pentest Copilot, cyber-harness, CHYing-agent, Hexstrike-redteam, pentest-ai, LazyOwn, H-Pentest, Incalmo, Virga, MCP Kali Server, ARIA-X, Mitsu, burp-ai-agent, RAPTOR, Blitz Strike, Nebula, Clearwing, BreachWeave, numasec, Pentest Harness, Agentic Bug Hunter, 0security, Sage (Mythic), PentestCode, hackingBuddyGPT, AutoPentester, PentesterFlow, Pentest Agent Suite, Cain, KaliGPT, Pensar Apex, Guardian, Cybermes, ARTEMIS, CTF Agent, OpenHack, RedAI, Cochise, Deadend CLI, Ares, CLPZ, AutoRedTeam, Echidna and Mergen, plus four offensive prompt packs. Each folder is built from a review of the framework's source code and the public reporting on its use, except CLPZ: a private kit with no public code or report, added from the sanitized telemetry of the one intrusion where it was seen. Fourteen more frameworks whose consoles were found on the internet have smaller folders that say what the console and the tool look like, with the code behind each signal: AutoCVE, CyberStrike, Vulnerator AI, Decepticon, AIDA, BugTraceAI, Z3r0, AIRecon, LuaN1aoAgent, open-kritt, REDCELL, T3MP3ST, WormXGPT and Chufeng Agent Core.
- **AI agent behaviors.** Rules that point at an AI agent, whatever the framework or model behind it, in [`behaviors/`](behaviors).
- **General intrusion rules.** Steps seen in agent attacks that any attacker also takes, labelled as such, in [`general/`](general).
- **Decoys.** Bait an attacking agent takes and a person has no reason to touch: a honey user and application in Entra ID, a credentials document in SharePoint or OneDrive, a decoy Key Vault, storage account and SQL server, a canary secret in your real vaults, a honey AWS key and decoy `.env` and credential files, each with a Microsoft Sentinel, Splunk, Elastic and OpenSearch (ElastAlert) rule, in [`decoys/`](decoys). Every install rolls its own set, so there is no fixed decoy to learn.
- **Indicators and feeds.** One CSV of more than 1,800 sourced indicators, and the feeds generated from it.
- **Exposed consoles.** A dated list of addresses where one of these consoles answers on the internet, in [`exposure/`](exposure), with a [count per framework](#exposed-consoles). It is a record of what is exposed, not a detection feed.

Formats: KQL for Microsoft Sentinel and Defender XDR, Sigma, Suricata, Zeek, YARA and STIX 2.1, plus WAF rules for Cloudflare, AWS WAF and Azure WAF, and Amazon CloudWatch Logs Insights queries, metric filters and alarms. Splunk has one app for every framework. Elastic has one import with a rule for every framework.

## Try it in a minute

With Suricata installed, run the ARTEX rules over the sample capture in this repository:

```bash
git clone https://github.com/ThreatDefence/agentic-attack-detections
cd agentic-attack-detections
mkdir -p out
suricata -r frameworks/artex/tests/artex-sample.pcap -S frameworks/artex/suricata/artex.rules -l out -k none
cat out/fast.log
```

You should see alerts such as:

```text
[1:3800001:1] TD ARTEX user agent artex-<role>/1.0
[1:3800020:1] TD ARTEX placeholder probe path
[1:3800023:2] TD Unsigned alg none JWT in URI
```

The capture is test traffic written from the framework source code and published reports. It is not a recorded intrusion.

## Start here

| You have | Do this |
|---|---|
| Microsoft Sentinel | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FThreatDefence%2Fagentic-attack-detections%2Fmain%2Fdeploy%2Fsentinel%2Fagentic-attack-detections.json) One deployment creates every a