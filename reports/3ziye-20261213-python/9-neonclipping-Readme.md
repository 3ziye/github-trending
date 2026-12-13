# NeonClipping

**Paste a link. Get captioned 9:16 clips in about two minutes. Free, local, open-source.**

NeonClipping turns long YouTube / Twitch / Kick videos (or your own MP4) into vertical, captioned clips with a title and hook for each. Everything runs on your machine: no account, no subscription, no upload.

[![Star on GitHub](https://img.shields.io/github/stars/iamajmeena/neonclipping?style=for-the-badge&logo=github&label=Star%20on%20GitHub)](https://github.com/iamajmeena/neonclipping) [![Instagram](https://img.shields.io/badge/Follow-%40iamajmeena-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/iamajmeena/)

🌐 **Website with one-click Windows setup:** <https://iamajmeena.github.io/neonclipping/>

**Made by [Ajay K Meena](https://www.instagram.com/iamajmeena/)** (Director, DOP, colorist, DaVinci Resolve educator, Jaipur). If NeonClipping saves you time, please ⭐ star the repo and follow [@iamajmeena](https://www.instagram.com/iamajmeena/) on Instagram.

**Clip an 85-minute stream in 97 seconds, 100% locally, with zero API cost.** (measured, see [How it finds good moments](#how-it-finds-good-moments))

### NeonClipping compared with other clippers

| | **NeonClipping** | OpusClip (cloud) | Docker-based self-hosted clippers (SupoClip, OpenShorts, Reelsaw) |
|---|---|---|---|
| Where it runs | Your PC, nothing uploaded | Their servers | Your machine or server |
| Cost | Free, no account, no credits | Subscription / credits | Free (some need an LLM API key or Docker setup) |
| Install | One `.bat` on Windows, `install.sh` on Mac/Linux, no Docker | None (web) | Docker |
| YouTube + Twitch + Kick links | Yes | Yes | Mostly YouTube |
| Very long streams | Audio-first (79 MB for 85 min); 24 h video: pick the part, never downloads all | Upload limits apply | Often limited by length or disk |
| Gaming layouts (facecam + gameplay) | 11 layouts, automatic facecam finder | Limited | Varies |
| Live stream clipping | Yes, chat-spike based, phone remote | No | Rarely |
| Download quality | 1080p default, 4K option beside Get preview | n/a | Varies |
| Captions | 5 styles, 52 languages, Hinglish, on/off, quiet-part aware | Templates | Varies |

![demo](docs/demo.gif)

![UI](docs/neonclipping-ui.jpg)

📘 **Guides (Hindi + English, PDF):** [English](docs/NeonClipping-Guide-English.pdf) · [हिंदी](docs/NeonClipping-Guide-Hindi.pdf)  
🤖 **Let an AI agent install it for you:** copy [docs/NEONCLIPPING-AGENT-SETUP-PROMPT.txt](docs/NEONCLIPPING-AGENT-SETUP-PROMPT.txt) into Claude Code, Codex CLI or Cursor.

## How it finds good moments

Two modes, one button.

**⚡ Fast mode (default, videos over 10 min)** copies the trick that makes the fastest clippers fast: never look at the whole video.

1. Download **audio only** (79 MB for an 85-minute video, about 10 s).
2. Take the transcript for free from YouTube's own captions (word-timed). No speech model needed. For other sources a local Whisper model is used as the fallback.
3. Score the whole audio track for *sudden loudness jumps* (vs a 2-minute local baseline), *raised voices* (2–4 kHz energy) and quiet-to-loud transitions.
4. Take the best moments, read each one's transcript with a local LLM (Ollama) and let it score the moment, write a title and a hook. Snap the start and end to sentence boundaries inside your Min/Max length.
5. Download **only the chosen sections** of the video (not the whole file), trim exactly by matching their sound to the audio track, and render 1080x1920 clips with burned-in captions.

**🔬 Deep mode** downloads the whole video, adds optical-flow motion (OpenCV Farneback: fast objects, impacts, camera whips) and cut density to the audio signals, shortlists 4× more candidates and gives the LLM 15 seconds of context before and after each one.

Measured on one machine (RTX 2060, 16 threads), Fast mode, 3 clips each:

| Source | Time |
|---|---|
| 85-minute YouTube stream (YouTube captions) | **97 s** |
| 3-hour Twitch VOD (no captions, local speech model) | **136 s** |
| 90-second YouTube trailer | 21 s |
| 90-second local MP4 | 14 s |

Your numbers depend on network and CPU.

## How it decides what is a good moment

Every candidate moment is scored from several signals, then the best ones are kept:

| Signal | What it looks for |
|---|---|
| Loudness jump | A sudden boom or shout compared with the last two minutes |
| Raised voice | Energy in the 2–4 kHz band (screaming, yelling) |
| What is said | "oh my god", "oh shit", "run", "police", "bhaago", "arre yaar" and similar (English, Hinglish, Hindi) |
| On-screen action | Fast motion (optical flow), explosion-like flashes, red/blue light flicker, scene cuts |
| AI score | A small local LLM reads the transcript: emotion, punchline, payoff |

**It learns from you.** Generated moments have five-star controls in results and My clips. Ratings stay on your computer (`data/feedback.jsonl`). After at least eight **different moments**, with a useful mix of stronger/weaker rati