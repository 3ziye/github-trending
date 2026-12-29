<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/wasmdroid-header-dark.svg">
    <img src="docs/wasmdroid-header-light.svg" width="549" alt="wasmdroid">
  </picture>
</h1>

<p align="center">Real Android in a browser tab, for your apps and for your AI agent.</p>

<p align="center">
  <a href="https://wasmdroid.dev"><img src="https://img.shields.io/badge/Try_it_live-wasmdroid.dev-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Try it live: wasmdroid.dev"></a>
  <a href="#how-it-works"><img src="https://img.shields.io/badge/Docs-how_it_works-1f2328?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Docs: how it works"></a>
  <a href="https://github.com/Aditya1404Sal/wasmdroid/releases"><img src="https://img.shields.io/github/v/release/Aditya1404Sal/wasmdroid?filter=v*&sort=semver&label=Releases&style=for-the-badge&logo=github" alt="Releases"></a>
</p>

<p align="center">
  <a href="https://github.com/Aditya1404Sal/wasmdroid/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/Aditya1404Sal/wasmdroid/ci.yml?branch=main&label=CI&style=flat-square" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Aditya1404Sal/wasmdroid?style=flat-square" alt="License"></a>
  <a href="https://github.com/Aditya1404Sal/wasmdroid/stargazers"><img src="https://img.shields.io/github/stars/Aditya1404Sal/wasmdroid?style=flat-square" alt="Stars"></a>
  <a href="#features"><img src="https://img.shields.io/badge/Android-15_%7C_16_%7C_17-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 15, 16 and 17"></a>
  <a href="#how-it-works"><img src="https://img.shields.io/badge/runs_on-WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white" alt="Runs on WebAssembly"></a>
  <a href="relay/README.md#ai-agents"><img src="https://img.shields.io/badge/agents-MCP-1f2328?style=flat-square" alt="Agents over MCP"></a>
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Test your apps.</b> Drop in an APK, use adb and Android Studio, and watch its crashes live.
      <p align="center">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/apps.png">
          <img src="docs/screenshots/apps-light.png" alt="Android's app drawer in the phone: the apps that come with it">
        </picture>
      </p>
    </td>
    <td width="50%" valign="top">
      <b>Give your AI agent a phone.</b> It connects over MCP and uses the phone, while you watch.
      <p align="center">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/ai-panel.png">
          <img src="docs/screenshots/ai-panel-light.png" alt="An AI agent uses the phone: Android's Settings on the stage, and the AI panel beside it with “My agent” uses this phone and the agent's steps">
        </picture>
      </p>
    </td>
  </tr>
</table>

## Quick start

| Test an app | Connect an AI agent |
| --- | --- |
| 1. Open [wasmdroid.dev](https://wasmdroid.dev), choose Android 15, 16 or 17, and press Start.<br>2. Drop your `.apk` on the phone, or pick it: it installs.<br>3. For adb: run `curl -fsSL https://wasmdroid.dev/relay.sh \| sh`, turn on Allow adb in Debug, then `adb connect 127.0.0.1:15555`. | 1. On the agent's computer, run `curl -fsSL https://wasmdroid.dev/agent.sh \| sh`. It adds wasmdroid to Claude Code when `claude` is installed, and prints the command for any other client.<br>2. In the phone's controls, open AI and turn on Let an AI use this phone. Give the link to your agent.<br>3. Your agent calls `connect_phone` with the link. The page shows two check words; press Accept when they are the same as the agent's. You see each step, and Stop or a touch of yours takes the phone back. |

<details>
<summary>Windows</summary>

In PowerShell, the relay for adb or your own internet, and the agent's set-up:

```
irm https://wasmdroid.dev/relay.ps1 | iex
irm https://wasmdroid.dev/agent.ps1 | iex
```

</details>

## New in v12

- **The AI link:** AI, beside Debug. Turn on Let an AI use this phone, give the AI the link, and it drives the phone
  once you accept it. Stop or a touch of yours takes the phone back at once. While an AI is connected, the phone's
  internet goes through the AI's computer.
- **The agent's tools:** `wasmdroid-relay mcp` gives an MCP client 21 tools: connect to a phone or open one, see the
  screen (`screenshot`, `snapshot`), act (`tap`, `fill`, `type`, `press`, `swipe`, `scroll`, `wait_for`), manage apps
  (`install_app`, `launch_app`, `stop_app`, `list_apps`, `open_url`), read `logs` and `crashes`, and `ask_person` for a
  password, a code, a payment, a captcha or a confirmation.
- **The AI's own phones:** start your relay with `WASMDROID_AGENT=open` and your AI can open phones in new tabs of
  your default browser (`WASMDROID_BROWSER` names another), with no link: lite Android 17 phones by default. They are
  saved, and l