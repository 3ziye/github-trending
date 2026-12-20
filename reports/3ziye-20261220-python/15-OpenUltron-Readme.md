<div align="center">

<img src="assets/ultron-banner.png" alt="Open Ultron: the glowing red neural orb next to the word ULTRON" width="820">

# Talk to your PC. It answers. Then it does the work.

### One free, open-source Windows app: a full voice assistant **and** Pilot, an AI that drives your PC by voice. A free alternative to OpenAI's Skydive.

| 🎙️ **Ask it anything** | 🖱️ **Let it take the mouse** |
| :---: | :---: |
| <img src="assets/ultron-demo.gif" alt="The Ultron neural orb reacting to the wake word, listening, thinking and speaking" width="400"> | <img src="assets/pilot-demo.gif" alt="Pilot mode: an AI cursor clicks Calculator's buttons by itself and gets 42, then 56" width="400"> |
| *"Ultron, what's the weather, and when's my first meeting?"*<br>A spoken answer in a second or two. | *"Ultron, pilot mode. Add 12 and 30."* Then: *"Now multiply 7 by 8."*<br>An AI cursor clicks it all. Nobody touches the mouse. |

**One repo. $0. Windows 10/11. With Voice ID, it answers to you, not the TV.**

[![Stars](https://img.shields.io/github/stars/codeWithNitish01/OpenUltron?style=social)](https://github.com/codeWithNitish01/OpenUltron/stargazers)
[![License](https://img.shields.io/badge/license-Apache%202.0-green)](LICENSE)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6)](#quick-start)
[![Price](https://img.shields.io/badge/price-%240-brightgreen)](#is-it-really-free)
[![Local-first](https://img.shields.io/badge/servers-127.0.0.1%20only-red)](#privacy)

**[⚡ Quick start](#quick-start)** · [What you can say](#what-you-can-say) · [vs. Skydive](#pilot-vs-openai-skydive) · [All features](#everything-it-does) · [Privacy](#privacy)

</div>

---

## What you can say

Wake it with **"Ultron"**. Ask, and it answers out loud. Say **"pilot mode"**, and it takes the mouse.

| You say | What happens |
|---|---|
| 🌦️ *"Ultron, what's the weather, and when's my first meeting?"* | Answers out loud from your Google Calendar and the forecast. |
| ⏰ *"Ultron, remind me to call Mom at 7."* | Sets the reminder. You get it at 7. |
| 👀 *"Ultron, what's on my screen?"* | A **local** vision model looks and explains. The screenshot never leaves your PC. |
| 📧 *"Ultron, any new mail from my boss?"* | Reads your Gmail and can draft a reply. It never sends mail on its own. |
| 🎟️ *(example)* *"Pilot mode. Find flights from Hyderabad to Delhi this Friday."* | Opens the travel site, types the cities and date, hits **Search**. You pick the seat and pay. |
| ✍️ *(example)* *"Pilot mode. Post on X: I just taught my PC to listen to me."* | Writes the post in your open X tab, then waits for your **"yes"** before it hits Post. |
| 🎵 *(example)* *"Pilot mode. Open YouTube and play lo-fi music."* | Switches to YouTube, searches, clicks play. |

<sub>The Calculator run at the top is the only recorded Pilot demo so far. The Pilot rows marked "example" are things you can ask of what you can ask; how far it gets on a busy website depends on the site and the free model you use.</sub>

**No internet?** The voice assistant keeps working on a local model. **Someone else talking?** It ignores them: Voice ID only answers you.

---

## Why one repo beats three apps

You don't need a voice assistant from one project, a "computer use" agent from another and a paid plan for the good model. Ultron is all of it, in one install:

- 🎙️ **A real voice assistant.** Offline "Ultron" wake word, offline speech-to-text, spoken answers in a second or two, reminders, calendar, Gmail, web search, memory.
- 🖱️ **An AI that drives your PC.** Pilot reads the buttons on screen by name, the way a screen reader does, and clicks them for you. It's a free alternative to OpenAI's Skydive, and it runs on Windows today.
- 💸 **Free.** Free NVIDIA and OpenRouter models, or a local model on your own PC. No credit card, no subscription.
- 🔐 **It answers to you.** Voice ID learns your voice on your PC and ignores voices it doesn't recognise as yours, like the TV, a YouTube video or a friend shouting "Ultron".
- 🛑 **You stay in charge.** Press **Esc twice** or move your mouse and Pilot stops. It asks before anything that deletes, sends, buys or installs, and it refuses to type passwords or card numbers.
- 🧑‍💻 **Open source.** Apache 2.0. Read every line, change anything, ship your own.

If you want AI that works for you and not for a subscription, **a ⭐ is how more people find it.**

---

## Pilot vs. OpenAI Skydive

| | OpenAI Skydive | **Open Ultron** |
|---|---|---|
| Price | Paid ChatGPT Pro or Business Premium plan | **Free** |
| Runs on | macOS and Windows | **Windows 10/11** |
| Region limits | Pro: not yet in the EEA, UK or Switzerland | **None from us** |
| Open source | No | **Yes, Apache 2.0** |
| Works without internet | Not stated | **The voice assistant does** (local model). Pilot needs a model to plan clicks. |
| How it sees your screen | Live video of your whole desktop | Button and field names as text, plus one picture of a window only when an icon