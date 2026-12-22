<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="assets/branding/orb-banner.png" alt="iCode Dive — Say it. Dive does it. The open-source alternative to OpenAI Skydive — the voice-first computer-use harness, and the Orb for coding agents." width="100%" />
</p>

<p align="center">
  <strong>Say it. Dive does it.</strong><br/>
  The open-source alternative to OpenAI Skydive — the voice-first, cross-platform computer-use harness.<br/>
  One voice for desktop actions and your coding agents: Claude Code, Codex, Gemini CLI, Cursor, GitHub Copilot, Windsurf, Cline, Amp, Qwen Code, Goose, OpenCode and Pi.
</p>

<p align="center">
  <a href="https://github.com/icodehq/icode-dive/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/icodehq/icode-dive?style=flat&color=08C"></a>
  <a href="LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/github/license/icodehq/icode-dive?style=flat&color=08C"></a>
  <img alt="Platform: cross-platform" src="https://img.shields.io/badge/platform-cross--platform-08C?style=flat">
  <img alt="Telemetry: none" src="https://img.shields.io/badge/telemetry-none-08C?style=flat">
  <img alt="Version: v0.5.6" src="https://img.shields.io/badge/version-v0.5.6-08C?style=flat">
</p>

<p align="center">
  <a href="https://icodehq.vercel.app/"><strong>Website</strong></a> &nbsp;·&nbsp;
  <a href="https://icodehq.github.io/icode-dive/"><strong>Dive site</strong></a> &nbsp;·&nbsp;
  <a href="https://icodehq.github.io/icode-dive/preview/dive-orb.html"><strong>Orb preview</strong></a> &nbsp;·&nbsp;
  <a href="https://icodehq.github.io/icode-dive/realtime-models/"><strong>Realtime models primer</strong></a> &nbsp;·&nbsp;
  <a href="https://icodehq.github.io/icode-dive/evaluating-realtime-models/"><strong>Realtime eval</strong></a> &nbsp;·&nbsp;
  <a href="#features"><strong>Features</strong></a> &nbsp;·&nbsp;
  <a href="#architecture"><strong>Architecture</strong></a> &nbsp;·&nbsp;
  <a href="#install"><strong>Build &amp; install</strong></a> &nbsp;·&nbsp;
  <a href="#roadmap"><strong>Roadmap</strong></a>
</p>

<p align="center">
  <sub><strong>Also from iCode</strong></sub><br/>
  <a href="https://github.com/icodehq/icode-workbench">
    <img src="assets/branding/icode-workbench.svg" alt="" width="28" valign="middle" />
    <strong>iCode Workbench</strong> — Run a fleet of agents. Keep the judgment.
  </a><br/>
  The open-source agent development environment for Claude Code, Codex, OpenCode and Pi.<br/>
  Per-session Git worktrees, persistent terminals, in-place review, local / WSL / remote hosts, no telemetry.<br/>
  <a href="https://icodehq.vercel.app/workbench/#install"><strong>Download</strong></a> &nbsp;·&nbsp;
  <a href="https://icodehq.vercel.app/guides/">Guides</a> &nbsp;·&nbsp;
  <a href="https://github.com/icodehq/icode-workbench/stargazers">Star on GitHub</a>
</p>

<p align="center">
  🛠️ <strong>No hype. Hard engineering.</strong> We publish the results, including failures.
</p>

<p align="center">
  <strong>Why the realtime model alone is not enough.</strong> Today's realtime models are excellent eyes, ears and voices — not independent long-horizon planners. We benchmarked them. The data says the same thing.
</p>

<table align="center">
  <thead>
    <tr>
      <th align="left">Capability dimension</th>
      <th align="left">Qwen-Omni-Realtime</th>
      <th align="left">Gemini 4 Live</th>
      <th align="left">Doubao-Seed-Realtime-1.0</th>
      <th align="left">OpenAI gpt-realtime-2.1</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Visual grounding</td><td><strong>6/9 (67%)</strong></td><td><strong>6/9 (67%)</strong></td><td><strong>6/9 (67%)</strong></td><td>pending</td></tr>
    <tr><td>Multi-step tasks</td><td><strong>6/6 (100%)</strong></td><td><strong>5/6 (83%)</strong></td><td><strong>2/6 (33%)</strong></td><td>pending</td></tr>
    <tr><td>Screen reading (voice)</td><td><strong>9/9 (100%)</strong></td><td><strong>9/9 (100%)</strong></td><td><strong>9/9 (100%)</strong></td><td>pending</td></tr>
    <tr><td>Voice grounding (EN / noise / ZH)</td><td><strong>9/9 (100%)</strong></td><td><strong>9/9 (100%)</strong></td><td><strong>5/9 (56%)</strong></td><td>pending</td></tr>
    <tr><td>Tool calling (voice)</td><td><strong>3/3 (100%)</strong></td><td><strong>3/3 (100%)</strong></td><td><strong>3/3 (100%)</strong></td><td>pending</td></tr>
    <tr><td>Voice output</td><td><strong>3/3 (100%)</strong></td><td><strong>3/3 (100%)</strong></td><td><strong>3/3 (100%)</strong></td><td>pending</td></tr>
    <tr><td>Ambiguous instructions (voice)</td><td><strong>8/9 (89%)</strong></td><td><strong>7/9 (78%)</strong>*</td><td><strong>0/9 (0%)</strong></td><td>pending</td></tr>
    <tr><td>Interruption / recovery (probe)</td><td><strong>PASS 2/2</strong></td><td><strong>PASS 3/3</strong> (VAD barge-in)</td><td><strong>PASS 2/2</strong></td><td>pending</td></tr>
    <tr><td><strong>Voice-firs