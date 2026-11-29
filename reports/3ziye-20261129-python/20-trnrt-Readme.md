<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg">
    <img alt="TrnRT: the open LLM inference engine for AWS Trainium, by RunAnywhere" src="docs/assets/banner-dark.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/RunanywhereAI/trnrt/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/RunanywhereAI/trnrt/ci.yml?branch=development&style=flat-square&labelColor=161515&label=CI"></a>
  <a href="https://scorecard.dev/viewer/?uri=github.com/RunanywhereAI/trnrt"><img alt="OpenSSF Scorecard" src="https://img.shields.io/ossf-scorecard/github.com/RunanywhereAI/trnrt?style=flat-square&labelColor=161515&label=OpenSSF%20Scorecard"></a>
  <a href="LICENSE"><img alt="License: Apache 2.0" src="https://img.shields.io/badge/license-Apache%202.0-fd7014?style=flat-square&labelColor=161515"></a>
  <img alt="Python 3.13" src="https://img.shields.io/badge/python-3.13-fd7014?style=flat-square&labelColor=161515">
  <img alt="AWS Trainium2" src="https://img.shields.io/badge/AWS-Trainium2-fd7014?style=flat-square&labelColor=161515">
  <img alt="Neuron SDK 2.32" src="https://img.shields.io/badge/Neuron%20SDK-2.32-fd7014?style=flat-square&labelColor=161515">
</p>

<p align="center">
  <a href="#quickstart"><b>Quickstart</b></a> ·
  <a href="docs/RESULTS.md"><b>Benchmarks</b></a> ·
  <a href="docs/README.md"><b>Docs</b></a> ·
  <a href="docs/MEGAKERNELS.md"><b>Kernels</b></a> ·
  <a href="https://runanywhere.ai/blog/glm-5-3-flash-trainium2-nki-megakernels"><b>Blog post</b></a> ·
  <a href="https://runanywhere.ai"><b>runanywhere.ai</b></a>
</p>

**TrnRT** is an open inference engine for large language models on AWS Trainium. It serves an OpenAI-compatible API
from one `trn2.48xlarge`, runs decode as NKI megakernels (about one kernel per layer half), and keeps a prefix cache
across device and host memory. **GLM-5.3-Flash is the first supported model; more open models are on the way.**

How we built it, with the AgentX results: [Serving GLM-5.3-Flash on one Trainium2 box with NKI layer megakernels](https://runanywhere.ai/blog/glm-5-3-flash-trainium2-nki-megakernels).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/cards-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/cards-light.svg">
    <img alt="3.57M tokens per minute on one trn2.48xlarge (AgentX, batch 12). 24 ms batch-8 decode step, down from 32.2 ms with NKI megakernels. $0.040 per million tokens at the spot price, $0.167 on a capacity block." src="docs/assets/cards-dark.svg" width="100%">
  </picture>
</p>

## Where TrnRT stands

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/standing-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/standing-light.svg">
    <img alt="1.6 to 1.75 times H200's tokens per dollar at 1 to 8 users, 1.34 times at 12 users and 1.07 times at 16, and 3.5 to 5.2 times H100's at 12 to 32 users: InferenceX AgentX, one TrnRT engine of 8 Trainium2 chips against one 8-GPU node, at AWS Capacity Block prices." src="docs/assets/standing-dark.svg" width="100%">
  </picture>
</p>

On [InferenceX](https://github.com/SemiAnalysisAI/InferenceX) AgentX, which replays real coding-agent sessions, one TrnRT
engine (8 Trainium2 chips, half a `trn2.48xlarge`) delivers more tokens per dollar than one 8-GPU H200 node up to 16
concurrent users, and 3.5-5.2× an H100 node's from 12 to 32 users. All three run GLM-5.3-Flash's FP8 weights and are
priced at AWS's Capacity Block list prices.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/results-agentx-users-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/results-agentx-users-light.png">
    <img alt="AgentX total tokens per dollar by concurrent users: trn2 above H200 up to 16 users and above H100 at every concurrency, at AWS Capacity Block prices." src="docs/assets/results-agentx-users-dark.png" width="760">
  </picture>
</p>

| Users | Tokens per $: trn2 ÷ H200 | Tokens per $: trn2 ÷ H100 | P90 interactivity, tok/s per user: trn2 / H200 |
|---|---|---|---|
| 1 | **1.64×** | **1.52×** | 62.2 / 272 |
| 4 | **1.75×** | **1.74×** | 41.8 / 235 |
| 8 | **1.61×** | **2.01×** | 25.8 / 168 |
| 12 | **1.34×** | **3.53×** | 17.1 / 138 |
| 16 | **1.07×** | **3.82×** | 14.2 / 87.8 |
| 24 | 0.86× | **5.16×** | 11.4 / 78.7 |
| 32 | 0.81× | **4.95×** | 10.7 / 50.1 |

**Where we're behind.** Each trn2 user is slower: P90 interactivity (end to end, the wait for the first token
included) is 10.7-62.2 tok/s per user against H200's 50.1-272. At 24 and 32
users H200 delivers more tokens per dollar (0.81-0.86×), and on the 8K/1K fixed-length recipe, which has no prefix