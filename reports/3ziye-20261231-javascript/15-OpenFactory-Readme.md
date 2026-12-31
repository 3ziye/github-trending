<p align="center">
  <a href="https://openfactory.agently.dev/film.mp4"><img src="assets/film.webp" width="100%" alt="The film: OpenFactory opens in a terminal, shows every AI account as a card, the tokens of the week, the hours you use them and the six building blocks of a factory. Then Claude builds, Codex reviews and sends it back."></a>
</p>

<h1 align="center">OpenFactory</h1>

<h3 align="center">Made by <a href="https://agently.dev/?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=openfactory">Agently</a></h3>

<h2 align="center">The open standard for AI factories</h2>

<p align="center"><b>Running on the AI plans you already pay for.</b><br>Connect Claude Code, Codex, Grok and more in one terminal. One AI builds, another reviews, and you make the decisions.</p>

<p align="center"><b><a href="https://openfactory.agently.dev/film.mp4">Watch the film</a></b> · <b><a href="https://openfactory.agently.dev">Try the live demo</a></b> · <b><a href="#the-spec-a-factory-is-a-folder">Read the spec</a></b> · <a href="#start-here">Set up a factory</a></p>

<p align="center"><sub>Accounts, usage and the building blocks look like this today. The board and the task page of the film come next.</sub></p>

<p align="center">
  <a href="https://github.com/AgentlyLabs/openfactory/actions/workflows/test.yml"><img src="https://github.com/AgentlyLabs/openfactory/actions/workflows/test.yml/badge.svg" alt="Tests"></a>
  <a href="https://www.npmjs.com/package/@agentlylabs/openfactory"><img src="https://img.shields.io/npm/v/@agentlylabs/openfactory?label=version" alt="version"></a>
  <img src="https://img.shields.io/badge/dependencies-0-1A7A42" alt="No dependencies">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-6550B5" alt="MIT"></a>
</p>

<table>
<tr>
<td width="50%" valign="top"><a href="#connect-your-ai"><img src="assets/accounts.webp" width="100%" alt="Two Claude accounts side by side, each with its tokens of the week and how much of the five hours and of the week is used"></a><br><b>All your AI plans, one terminal</b><br>See every limit, and choose who answers.<br><b><a href="#connect-your-ai">Connect your AI</a></b></td>
<td width="50%" valign="top"><a href="#turn-your-agents-into-a-factory"><img src="assets/factory.webp" width="100%" alt="Four block characters on one conveyor belt: Find, Build, Check and Ship"></a><br><b>Your own AI factory</b><br>One AI builds, your tests check, another AI reviews.<br><b><a href="#start-here">Set up a factory</a></b></td>
</tr>
</table>

```bash
npm install -g @agentlylabs/openfactory   # once
openfactory                               # from then on, anywhere
```

It finds the AI tools you have. **One is missing? Press `Enter`, and its maker's own installer runs.**

> **No terminal? Use [Agently Rooms](#agently-the-same-idea-for-your-whole-company).** The same idea for your whole team, with nothing to host. **[Try Agently for free](https://agently.dev/?utm_source=github&utm_medium=readme&utm_campaign=openfactory)**

## Connect your AI

**You already pay for Claude, ChatGPT or Grok. Now they work side by side.**

<img src="assets/screen-accounts.png" width="100%" alt="The Accounts page with sample data: two Claude accounts, ChatGPT and Grok as cards, each with its tokens of the week and how much of the week and of the five hours is used. A third Claude account was found on this computer, and Enter adds it.">

- **Several accounts of one kind.** Work and private, each with its own sign-in. Check what your plans allow first.
- **Your sign-ins stay yours.** Each tool signs in by itself. OpenFactory never reads a password or a key, and needs no account of its own.

| | Several accounts | Chat | What is used | Builds and reviews |
|---|---|---|---|---|
| **Claude Code** | ✓ | ✓ | ✓ | ✓ |
| **Codex** | ✓ | ✓ | ✓ | ✓ |
| **Grok Build** | ✓ | ✓ | ✓ | With [a few lines of yours](docs/run.md#your-workers) |
| **Antigravity CLI** | | ✓ | ✓ | With [a few lines of yours](docs/run.md#your-workers) |
| **Gemini CLI** | ✓ | In its own app | | With [a few lines of yours](docs/run.md#your-workers) |
| **OpenCode** | | ✓ | | With [a few lines of yours](docs/run.md#your-workers) |

We use the first two ourselves. The others follow their own docs, and we have not signed in with them yet.

## See when a plan runs out

<img src="assets/screen-usage.png" width="100%" alt="The Usage page with sample data: the tokens of the last seven days for two Claude accounts, one on top of the other. Below it, at this pace, one of them runs out in 21 hours, and then every limit with when it starts again.">

**An estimate at your pace, before it happens.** With the hours you use it most, and tokens by day, account, project and model. It is counted on your computer and stays there.

## Know what every agent is doing

**The hard part of running five agents is noticing the one that went quiet.** Press `w`.

<img src="assets/screen-who.png" width="100%" alt="The list Who is doing what with sample