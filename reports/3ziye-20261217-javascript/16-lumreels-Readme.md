<p align="center">
  <a href="https://reels.lumtek.net"><img src="docs/img/readme/banner-en.jpg" alt="LumReels: type your content, pick a style, AI codes the scene and renders a 9:16 video" width="100%"></a>
</p>

<p align="center"><b>English</b> · <a href="README.vi.md">Tiếng Việt</a></p>

<p align="center">
  <a href="https://reels.lumtek.net"><img alt="Browse the styles" src="https://img.shields.io/badge/browse_styles-reels.lumtek.net-ff4f6d?style=for-the-badge"></a>
  <a href="LICENSE"><img alt="MIT" src="https://img.shields.io/badge/license-MIT-a46bff?style=for-the-badge"></a>
  <img alt="Node 22+" src="https://img.shields.io/badge/node-22%2B-3c873a?style=for-the-badge&logo=node.js&logoColor=white">
  <img alt="MCP ready" src="https://img.shields.io/badge/MCP-ready-111?style=for-the-badge">
  <a href="https://pahadiji.github.io/star-catcher/r/lumtekvn/lumreels/"><img alt="Star Catcher" src="https://pahadiji.github.io/star-catcher/badge/lumtekvn/lumreels/trending.svg"></a>
</p>

<p align="center">
  <b>LumReels</b> turns a piece of text into a 1080×1920 vertical video in one of 160+ visual styles.<br>
  No stock footage and no drag-and-drop templates. The AI reads a written description of the style and <b>codes a brand-new HTML/SVG/WebGL scene</b> for your content. Then it renders an MP4 with music, sound effects and an English or Vietnamese voice-over.
</p>

<p align="center">
  <img src="docs/img/readme/demo.webp" alt="Six videos made with LumReels: black hole, ten materials, risograph poster, nacre desert, PS1 low-poly game, long-exposure light trails" width="100%">
  <br><sub>Black hole · Ten materials · Risograph poster · Nacre desert · PS1 low-poly game · Long-exposure light trails</sub>
</p>

<p align="center"><b>Quick start (Windows):</b> 1. Download <a href="https://github.com/lumtekvn/lumreels/releases/latest/download/LumReels-Setup.zip"><code>LumReels-Setup.zip</code></a> · 2. Extract it and double-click <code>LumReels-Setup.cmd</code> · 3. Open LumReels, paste an Anthropic key or use Claude Code or a local model, and make your first video.</p>

---

## What it does

|  |  |
|---|---|
| 🎬 **160+ styles** | Faceless explainers, ads, mixed-media and Vietnamese culture: cosmic shaders, low-poly 3D, paper cut-outs, 8-bit pixel art, risograph, terminal UIs… Each style is a text file (palette, fonts, layout, beat-by-beat timing), not a video. |
| ✍️ **AI writes the scene** | Claude writes a fresh scene for every piece of content, then checks its own preview frames and fixes what it sees. A **Rewrite script** button fits your text into the style's slots. |
| 🔊 **Sound included** | 6 music styles and ~30 sound effects, all synthesized and synced to the motion. English voices come from Kokoro and Vietnamese voices from VieNeu, both running locally with edge-tts as fallback. Mixed to −14 LUFS. Swap music or voice without re-rendering the picture. |
| 🧩 **Many styles at once** | Turn on **Pick multiple**, choose up to 12 styles, type your content once: one video per style (also `POST /api/jobs/batch`, `--template 009,045`, MCP `templateIds`). |
| 🤖 **Built for AI agents** | MCP server, CLI and REST. Claude, Codex or any agent can create a video, submit a scene, preview, render, schedule, and drop the MP4 into a Google Drive folder. |
| ⏱️ **3 seconds to 10 minutes** | Type `90` or `1:30`. Long videos are split into scenes, and every frame is a pure function of time, so renders are deterministic. |
| 🔤 **Typography that holds up** | 25 font families with full Vietnamese diacritics. Missing glyphs, overflowing text and tiny type are flagged before rendering. |
| ✂️ **Edit your own footage** (beta) | Drop in a talking-head clip you filmed and pick an edit style: LumReels transcribes it (Whisper large-v3, Vietnamese), lets Claude cut the pauses, false starts and retakes, then adds word-timed captions, punch-in zooms, a 9:16 reframe that follows your face, your music ducked under your voice and sound effects, mixed to −14 LUFS. Revise in plain words ("cut the first 3 seconds", "fewer zooms") without re-analysing. One-time setup: `node edit/setup.mjs` (Python 3.10–3.12, ~6 GB with the speech model). UI tab, `node cli.mjs edit`, REST `/api/edits`, MCP `edit_video`. |
| 🎞️ **Long video to reels** (beta) | Paste a file path or a YouTube link (yt-dlp, only videos you have the rights to) of a podcast or livestream up to 4 hours: LumReels transcribes it in resumable 5-minute blocks, Claude picks moments that stand on their own, scores them 0–100 and says why. Review, nudge the edges, pick a style per clip, then build each one into a 9:16 reel you can keep editing in Studio, or let it auto-build the top N. UI tab, `node cli.mjs long`, REST `/api/longs`, MCP `cut_long_video`. |
| 🎥 **B-roll** (beta) | In Edit, LumReels reads what you say and suggests matching cutaways: free stock from Pexels and Pixabay (your own free key), your own clips from **My footage** (tag them, say the tag, it cuts in), or a segment you pick 