<p align="center">
  <a href="https://reels.lumtek.net"><img src="docs/img/readme/banner-en.jpg" alt="LumReels: type your content, pick a style, AI codes the scene and renders a 9:16 video" width="100%"></a>
</p>

<p align="center"><b>English</b> · <a href="README.vi.md">Tiếng Việt</a></p>

<p align="center">
  <a href="https://reels.lumtek.net"><img alt="Browse the styles" src="https://img.shields.io/badge/browse_styles-reels.lumtek.net-ff4f6d?style=for-the-badge"></a>
  <a href="LICENSE"><img alt="MIT" src="https://img.shields.io/badge/license-MIT-a46bff?style=for-the-badge"></a>
  <img alt="Node 22+" src="https://img.shields.io/badge/node-22%2B-3c873a?style=for-the-badge&logo=node.js&logoColor=white">
  <img alt="MCP ready" src="https://img.shields.io/badge/MCP-ready-111?style=for-the-badge">
  <a href="https://zernio.link/nam-nguyen"><img alt="Publish with Zernio" src="https://img.shields.io/badge/publish-Powered_by_Zernio-111?style=for-the-badge"></a>
  <a href="https://pahadiji.github.io/star-catcher/r/lumtekvn/lumreels/"><img alt="Star Catcher" src="https://pahadiji.github.io/star-catcher/badge/lumtekvn/lumreels/trending.svg"></a>
</p>

<p align="center">
  <b>LumReels turns a piece of text into a video in one of 160+ styles: the AI codes a brand-new animated scene for your words and renders it to MP4 (vertical 9:16, or 16:9, 4:3, 3:4) with music and voice-over.</b>
</p>

<p align="center">
  <img src="docs/img/readme/demo.webp" alt="Six videos made with LumReels: black hole, ten materials, risograph poster, nacre desert, PS1 low-poly game, long-exposure light trails" width="100%">
  <br><sub>Black hole · Ten materials · Risograph poster · Nacre desert · PS1 low-poly game · Long-exposure light trails</sub>
</p>

**Why LumReels**

- **Music with no copyright claims.** 8 music styles and ~30 sound effects are synthesized on your computer for each video: nothing licensed, nothing to download.
- **Voices that run on your computer.** English (Kokoro) and Vietnamese (VieNeu) voice-overs are generated on your computer, not by a cloud service; edge-tts (online) is only a fallback.
- **One-command install.** One line on macOS / Linux, one double-click on Windows.
- **Local AI models if you want them.** Ollama or LM Studio can write the scenes instead of a paid API, alongside Claude, OpenRouter, DeepSeek and Gemini.
- **Long video to reels.** Drop in a podcast or livestream up to 4 hours and get scored clips that stand on their own.
- **Works inside your coding agent.** A plugin for Claude Code, Codex CLI and Gemini CLI: type `/lumreels:make-video` and one sentence ([how](#use-it-from-your-coding-agent)).

**Install**

- **macOS / Linux:** `curl -fsSL https://raw.githubusercontent.com/lumtekvn/lumreels/main/install/unix/install.sh | bash` then run `lumreels`
- **Windows:** download [`LumReels-Setup.zip`](https://github.com/lumtekvn/lumreels/releases/latest/download/LumReels-Setup.zip), extract it, double-click `LumReels-Setup.cmd`

Then paste an Anthropic key, or use Claude Code or a local model, and make your first video. Watch every style with sound on **[reels.lumtek.net](https://reels.lumtek.net)** · [Install details](#install)

<p align="center">
  <br>
  <a href="https://zernio.link/nam-nguyen">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/img/partners/zernio-logo-white.svg">
      <img src="docs/img/partners/zernio-logo-primary.svg" alt="Zernio" height="32">
    </picture>
  </a>
  <br><br>
</p>

<p align="center">
  <b>Publishing partner: Zernio.</b> Post finished videos from the <b>Publish</b> tab to TikTok, YouTube, Facebook, X and more. We test-posted to all four through LumReels.<br>
  The first 2 connected accounts are free. Posting to X is billed separately, per API call, from your Zernio balance.<br>
  <sub>Zernio links in this README are affiliate links: Lumtek earns a commission if you subscribe through them. Setup: <a href="#publish-with-zernio">Publish with Zernio</a>.</sub>
</p>

---

## What it does

No stock footage and no drag-and-drop templates. The AI reads a written description of the style and **codes a brand-new HTML/SVG/WebGL scene** for your content, checks its own preview frames, then renders an MP4 with music, sound effects and an English or Vietnamese voice-over: vertical 9:16 (1080×1920) by default, or 16:9 (1920×1080), 4:3 (1440×1080) and 3:4 (1080×1440).

|  |  |
|---|---|
| 🎬 **160+ styles** | Faceless explainers, ads, mixed-media and Vietnamese culture: cosmic shaders, low-poly 3D, paper cut-outs, 8-bit pixel art, risograph, terminal UIs… Each style is a text file (palette, fonts, layout, beat-by-beat timing), not a video. |
| ✍️ **AI writes the scene** | Claude writes a fresh scene for every piece of content, then checks its own preview frames and fixes what it sees. A **Rewrite script** button fits your text into the style's slots. |
| 🔊 **Sound included** | 8 music styles and ~30 sound effects, all synthesized and synced to the motion. E