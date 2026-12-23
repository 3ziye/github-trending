<p align="center">
  <img src="docs/assets/droidpod-icon.png" width="96" alt="DroidPod app icon">
</p>

<h1 align="center">DroidPod</h1>

<p align="center"><strong>Give your AI agent a real phone.</strong><br>One APK. No PC. No root.</p>

<p align="center">
  <a href="https://github.com/HyunSeob/droidpod/actions/workflows/ci.yml"><img src="https://github.com/HyunSeob/droidpod/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/HyunSeob/droidpod/releases"><img src="https://img.shields.io/github/v/release/HyunSeob/droidpod?sort=semver" alt="Release"></a>
  <a href="https://github.com/HyunSeob/droidpod/stargazers"><img src="https://img.shields.io/github/stars/HyunSeob/droidpod" alt="GitHub stars"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Android-9%2B%20%C2%B7%20arm64%20%2F%20armeabi--v7a%20%2F%20x86__64-3DDC84" alt="Android 9+ arm64, armeabi-v7a and x86_64">
  <img src="https://img.shields.io/badge/MCP-Streamable%20HTTP%20%2B%20OAuth%202.0-8A2BE2" alt="MCP Streamable HTTP + OAuth 2.0">
</p>

Turn a spare Android phone into a remote MCP server. Your agent can open native apps,
read the screen and reply to notifications.

<p align="center">
  <a href="https://hyunseob.github.io/droidpod/install.html"><strong>Install &amp; connect</strong></a> ·
  <a href="https://hyunseob.github.io/droidpod/?scene=apps#stage">Explore all three demos</a> ·
  <a href="#documentation">Documentation</a>
</p>

<p align="center">
  <a href="https://hyunseob.github.io/droidpod/?scene=apps#stage"><img src="docs/assets/booking-demo.gif" width="704" alt="Simulated demo of an agent finding a dinner reservation and sharing the time, address and map in a WhatsApp family chat"></a><br>
  <em>Simulated demo · An agent finds a dinner reservation and shares it in a WhatsApp family chat.</em>
</p>

## What can it do?

Try these prompts with a paired agent. The examples depend on the apps and accounts on your phone.

| Ask your agent | What happens on Android |
| --- | --- |
| “What did I miss while I was away?” | The agent reads recent notifications and summarizes them. |
| “Use the Open button on the report download.” | It checks the active notification and [sends the selected button](docs/tools.md#notification-buttons) without opening the shade. |
| “Reply to Mina that I’ll be ten minutes late.” | It uses the notification’s inline reply if the app offers one. |
| “Find tonight’s reservation and send the address to Family.” | It reads the booking, switches to the chat app and sends the details. |
| “Compare the two coupons and show me the total before I order.” | It checks the cart and reports the discounted price. |
| “Which calendar apps are installed?” | It searches the list of launchable apps without opening them. |

For event-driven workflows, a [notification webhook](docs/webhook.md) can forward new alerts
from selected apps to your own endpoint.

## Why DroidPod?

DroidPod runs the MCP server on the phone itself. You can leave the phone on Wi-Fi
and turn off your computer.

| | Desktop agent using ADB over USB | DroidPod |
| --- | --- | --- |
| Where the phone connection runs | On a connected computer | Inside the Android app |
| Setup on the phone | Enable USB debugging and authorize the computer | Grant Accessibility and notification access |
| How the agent connects | Through the computer’s ADB tools | Over HTTPS with MCP and OAuth |
| How to stop access | Disconnect USB or revoke debugging authorization | Tap **Pause** or **Revoke All** |

## Quick start

Use a **spare Android 9+ device (64-bit ARM, 32-bit ARM or `x86_64`)**, a [Tailscale account](https://tailscale.com)
and a client that supports remote MCP over Streamable HTTP with OAuth.

> **Runs on** Samsung, Xiaomi, Motorola and OnePlus devices with Android 10, 13, 15, 16 and 17, as tested by
> the project and its users ([device list](docs/setup.md#tested-on)). DroidPod is still an early release:
> review [what an agent can access](#security-and-privacy) before pairing.

<p align="center">
  <a href="https://hyunseob.github.io/droidpod/install.html"><img src="docs/assets/install-qr.png" width="164" alt="Scan on Android to install DroidPod"></a><br>
  <strong>Scan on Android to install</strong> · <a href="https://github.com/HyunSeob/droidpod/releases/latest">GitHub Releases</a>
</p>

1. **Install the APK.** Scan the QR code or open [Install & connect](https://hyunseob.github.io/droidpod/install.html)
   on the phone. For `x86_64`, choose the `-x86_64.apk` file when you [download the APK and checksums](https://github.com/HyunSeob/droidpod/releases/latest).
2. **Complete the in-app checks.** Allow notifications, Accessibility and notification access,
   then exempt DroidPod from battery optimization. On Android 13+, you may need
   **App info → ⋮ → Allow restricted settings** first.
3. **Sign in to Tailscale.** Enable MagicDNS and HTTPS certificate