<h1 align="center"><img src="assets/app-icons/egg/readme-icon.png" width="40" height="40" align="absmiddle" alt="Go Bot App icon">&nbsp;&nbsp;go-bot&nbsp;&nbsp;<img src="assets/brand/readme-spacer.svg" width="40" height="40" align="absmiddle" alt=""></h1>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="assets/companions/headphone-fluff/original.png" width="184" alt="Go Bot default companion with spiral headphones">
</p>

go-bot is a Go-based Harness system and a self-hosted personal
agent. It offers an open-source alternative to [Meta Muse](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/),
[OpenAI dots](https://openai.com/index/introducing-dots/), and
[Grok Bot](https://help.x.com/en/using-x/about-grok).
Run locally with Docker for personal use, development, and testing.

Go Bot remembers your context and stays attentive to what matters to you,
bringing useful discoveries and ideas into the conversation on its own.

- **Personal Spaces.** Describe the dashboard, planner, or tool you need. Go Bot builds an interactive Space just for you, which you can keep refining through conversation.
- **Web research and browser automation.** Search the web through a configured provider. Use Chromium to navigate pages, interact with forms, and capture screenshots.
- **Image generation and editing.** Generate images from text or use uploaded images as references. Results appear directly in chat.
- **Office documents.** Read, create, and edit Word, PowerPoint, and Excel files with OfficeCLI, and deliver them as downloadable attachments.
- **Long-term memory and cross-session recall.** Save user preferences and agent notes per account, and search past conversations when a task needs earlier context.
- **Proactive work and follow-up.** Enable proactive assistance to connect new information with your goals, advance work, maintain Spaces and other content, explore new leads, and share important updates when useful.

Use the Web, desktop, or mobile client for chat, file browsing, and downloads.
Use the Controller's HTTP and server-sent events (SSE) API to
build your own mobile, desktop, or messaging interface. [HTTP API](docs/api.md) · [Minimal frontend example](examples/frontend-minimal/index.html)

[Configuration](docs/configuration.md) · [Deployment](docs/deployment.md) · [HTTP API](docs/api.md) · [Architecture](docs/architecture.md) · [Plugins](https://github.com/xyc999-ai/go-bot-plugins)

<p align="center">
  <a href="https://github.com/xyc999-ai/go-bot/releases/latest"><img src="assets/downloads/macos-arm64.svg" alt="Download Go Bot for macOS Apple Silicon (ARM64)"></a>
  <a href="https://github.com/xyc999-ai/go-bot/releases/latest"><img src="assets/downloads/macos-x64.svg" alt="Download Go Bot for macOS Intel (x64)"></a>
  <a href="https://github.com/xyc999-ai/go-bot/releases/latest"><img src="assets/downloads/windows-x64.svg" alt="Download Go Bot for Windows x64"></a>
  <a href="https://github.com/xyc999-ai/go-bot/releases/latest"><img src="assets/downloads/android-arm64.svg" alt="Download Go Bot for Android ARM64"></a>
  <a href="https://testflight.apple.com/join/8xEKEN6b"><img src="assets/downloads/ios-testflight.svg" alt="Download Go Bot for iOS via TestFlight"></a>
</p>

The macOS, Windows, and Android badges open the latest Release. Choose your platform's installer under
**Assets**. The iOS badge opens the TestFlight invitation to install the beta app.
Desktop clients connect to a Controller running on the same computer;
iOS and Android connect to a reachable Controller URL. Start Controller with the
[Quickstart](#quickstart). The [Web client](#web-and-desktop) is included with Controller
and opens in your browser without a separate download.

## New feature: Spaces, made for you

**Your own Space, customized by you.** Describe what you need in everyday language,
and turn an idea into a personal dashboard, planner, interactive tool, or 3D game inside Go Bot.
Bring together the things that matter to you, in a way that fits your life.

Start with a family hub for daily plans, shared tasks, spending, and trips—or create
something entirely your own. Open it from the conversation or sidebar, use it directly,
and keep your updates saved. When your needs change, tell Go Bot what to adjust:
the layout, the content, or the features. Your Space grows with you.

<table align="center" width="100%">
  <tr>
    <td width="33%" valign="top" align="center">
      <video src="https://github.com/user-attachments/assets/58b53c44-06d1-42b9-8b1e-a351f4d228ba" controls><a href="docs/showcase/mobile/spaces-family-life-en.mp4">Watch the demo</a></video>
    </td>
    <td width="33%" valign="top" align="center">
      <video src="https://github.com/user-attachments/assets/baa8af6c-e670-4c51-a038-963b08a4dc10" controls></video>
    </td>
    <td width="33%" valign="top" align="center">
      <video src="https://github.com/user-attachments/assets/b0