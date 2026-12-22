# Search and summarize your chats in ChatGPT, Gemini, or Claude Code

[![CI](https://img.shields.io/github/actions/workflow/status/ConnectChats/ConnectChats/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/ConnectChats/ConnectChats/actions/workflows/ci.yml)
[![Attested builds](https://img.shields.io/github/actions/workflow/status/ConnectChats/ConnectChats/attest.yml?branch=main&style=flat-square&label=Attested)](https://github.com/ConnectChats/ConnectChats/attestations)
[![OpenSSF Scorecard](https://img.shields.io/ossf-scorecard/github.com/ConnectChats/ConnectChats?style=flat-square&label=OpenSSF)](https://scorecard.dev/viewer/?uri=github.com/ConnectChats/ConnectChats)
[![Encryption](https://img.shields.io/badge/Encryption-X25519%20%C2%B7%20AES--256--GCM-2ea44f?style=flat-square)](#how-it-works)
[![License: MIT and AGPL-3.0](https://img.shields.io/badge/License-MIT%20%7C%20AGPL--3.0-0969da?style=flat-square)](#license)

ConnectChats is a plugin for your AI assistant. Link WhatsApp, Telegram, or Slack, choose which chats to share, and ask what you missed. Your assistant can find a decision buried in a group chat or draft a reply for you to approve.

[![Connect all your chats to your AI. ChatGPT is selected beside Claude and Gemini. Asked where Sophie said to meet, it answers “Café Lumen, by the window.”](docs/images/connectchats-cover.png)](https://connectchats.com/app/demo)

**[Try the sample WhatsApp account](https://connectchats.com/app/demo)** · [Set up your AI assistant](https://connectchats.com/setup.md) · [Watch the ChatGPT demo](https://connectchats.com/demo/connectchats-chatgpt.mp4)

## Host it yourself in one click

<p>
  <a href="https://render.com/deploy?repo=https://github.com/ConnectChats/ConnectChats"><img src="docs/images/deploy-render.svg" alt="Deploy to Render" height="32"></a>
  <a href="https://www.heroku.com/deploy?template=https://github.com/ConnectChats/ConnectChats"><img src="docs/images/deploy-heroku.svg" alt="Deploy to Heroku" height="32"></a>
  <a href="https://cloud.digitalocean.com/apps/new?repo=https://github.com/ConnectChats/ConnectChats/tree/main"><img src="docs/images/deploy-digitalocean.svg" alt="Deploy to DigitalOcean" height="32"></a>
  <a href="https://codespaces.new/ConnectChats/ConnectChats?quickstart=1"><img src="https://github.com/codespaces/badge.svg" alt="Open in GitHub Codespaces" height="32"></a>
</p>

Each button deploys **ConnectChats self-hosted** from [`selfhost/`](selfhost/) with a Postgres database. Open its dashboard, create your passkey, and link your chat apps: **WhatsApp** (QR code), **Telegram** (your own account), **Slack**, and through mautrix's bridges **Discord, Signal, Instagram, Messenger, X, Bluesky, Google Messages, LinkedIn and LINE**.

Messages are stored encrypted with the code in this repository, and your AI app (ChatGPT, Claude, Gemini, Cursor…) lists, reads and searches them over MCP. [`selfhost/README.md`](selfhost/README.md) has the details, and `docker compose up` runs it on your own machine.

The hosted service at [connectchats.com](https://connectchats.com) adds more apps, chat-by-chat sharing, drafts, and passkey protection of the data key.

## The public encryption core

The code that encrypts stored messages in [ConnectChats](https://connectchats.com), published so that anyone can read how it works.

ConnectChats promises this:

> Stored messages are encrypted with a key that only your passkey can unlock. We keep no copy of that key, so we cannot read your stored messages.

The promise is for accounts protected by a passkey. An account can also be used without one; the service then keeps its key, as [Opening](#opening) describes.

This repository is the server code behind that sentence, and a self-hosted version of the service built on it (`selfhost/`, see above). The rest of the service (the dashboard, the tools for AI apps, accounts, infrastructure) is in a private repository, which includes this one as a git submodule at a fixed commit and calls it. The code here is the code the service runs, not a copy written for show.

The promise is about text at rest. It is not end-to-end encryption, and the section [When text is readable](#when-text-is-readable) lists where the server does see text.

## How it works

Every user has a **data key**: an X25519 private key. The server stores the public half. The private half is created in the browser and stored on the server only wrapped with a key that comes from the user's passkey (WebAuthn PRF), which never leaves the user's device. Accounts without a passkey are the exception (see [Opening](#opening)). The browser code that does this is part of the dashboard and is not in this repository.

Two services use the code here:

- The **backend** (Go, `go/`) receives messages from the chat apps and stores them. It only ever has the public half of a data key, so it can seal text and cannot open it.
- The **Worker** (Cloudflare Workers, TypeScript) answers the dashboard and the AI