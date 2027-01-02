# MIT + No Capture License (`MITNC-1.1`)

[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE)
[![Frozen: MITNC-1.0](https://img.shields.io/badge/Frozen-MITNC--1.0-lightgrey.svg)](https://github.com/the-shop/mitnc/blob/v1.1/versions/MITNC-1.0/LICENSE)

**`NC` means No Capture — NOT Creative Commons NonCommercial.** Commercial use, forks, and resale are 100% free for everyone who is not an Excluded Party.

`MITNC-1.1` gives MIT-style rights to use, copy, modify, merge, publish, distribute, sublicense, and sell code, research, prose, benchmarks, datasets, and weights — and reserves every right, including all text-and-data-mining rights (EU 2019/790 Art. 4(3)), against AI labs that capture public knowledge and then lock the public out.

## Why `MITNC-1.1` Exists

`MITNC-1.0` ("No Claude") excluded one named company for one announcement. `MITNC-1.1` replaces the name with a timeless, conduct-based rule: any lab that trains on public knowledge and then cripples public research while keeping its own models free, or VIP-gates frontier models to a hand-picked few, loses the license. Stop the conduct, and 30 days later the rights come back.

## Who Is Excluded vs. Unaffected

**Excluded** — an entity whose **Controlled Group** (parents, subsidiaries, sister companies, predecessors, assignees, joint ventures, funded proxies) trains or commissions a general-purpose AI model on publicly available third-party works **and**, for that model or its family or successor lineage, does either:

1. **Asymmetric Research Restriction** — blocks or degrades lawful science, software, security, or AI/ML research (pretraining, architecture, tokenizers, optimizers, scaling) for the public while its internal model stays unrestricted; or
2. **Asymmetric VIP Gating** — ships a frontier model or capability tier to an invitation-only, vetted, government-picked, or exclusive partner group while the public cannot get an equivalent on fair published terms.

Also excluded: staff and contractors **only while acting for** that group, and any crawler, pipeline, harness, model, or service run by or for it. Cloud distributors, marketplaces, and hosts are covered **only while and to the extent** they host, fine-tune, evaluate, operate, or sell an excluded model for an Excluded Party, or feed it training/evaluation data — never their unrelated products, open-source teams, or other customers.

**Unaffected** — everyone else: individuals, startups, companies, researchers, and labs that do neither. Explicit safe harbors (Section 2(b)):

- releasing unrestricted open weights of the uncapped or gated model (or an equivalent one);
- narrow safeguards against unlawful acts, CSAM, non-consensual intimate imagery, CBRN weapons, or unauthorized active cyberattacks or malware — never as a pretext;
- sanctions, export controls, and binding law;
- one non-commercial pre-release / red-team window of up to 90 days per model family;
- for VIP gating (Section 2(a)(ii)) only: internal models, peer-review checkpoints (up to 180 days), single-client bespoke models, and narrow defensive cyber/bio vetting programs — while public frontier access stays open;
- published pricing, usage quotas, and objective capacity waitlists.

**Your AI tools still work.** A non-Excluded user may paste the Work into any AI service for their own purposes. The service may only run ephemeral session inference, transient caching, and legally required abuse logging for that user — it gets zero right to retain, train, evaluate, benchmark, or distill, whatever its terms of service say.

**Good faith + exit ramp.** You are not in breach for dealing in good faith with a party whose Excluded status was never publicly announced and that you had no notice of. A lab that cures publicly and verifiably for 30 consecutive days gets prospective rights back automatically (absent an uncured breach).

**No blacklist, no registry.** Status comes from the LICENSE text and verifiable conduct — nobody maintains a list.

## How to Apply `MITNC-1.1` (30 Seconds)

From your project root (replace `YOUR NAME`; refuses to overwrite an existing `LICENSE`; a failed download writes nothing):

```bash
tmp=$(mktemp -d) && {
  curl -fsSL https://raw.githubusercontent.com/the-shop/mitnc/v1.1/LICENSE -o "$tmp/in" \
    && awk -v n="YOUR NAME" '{if(!d && $0=="Copyright (c) 2026 The Shop"){$0="Copyright (c) 2026 " n; d=1} print}' "$tmp/in" > "$tmp/out" \
    && (set -C; cat "$tmp/out" > LICENSE)
  st=$?; rm -rf "$tmp"; (exit "$st")
}
```

**Upgrading from `MITNC-1.0`:** only if you hold the copyright or have written consent from every contributor. Copies already released under 1.0 stay under 1.0; its text is frozen at [`versions/MITNC-1.0/LICENSE`](versions/MITNC-1.0/LICENSE).

MITNC-1.1 is **platform-agnostic** — use it on any forge, self-hosted site, registry, model hub, preprint archive, or file release whose terms permit custom source-available l