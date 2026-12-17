# ContentSkills

Make short vertical videos with your AI agent, and review them in a web app. Your agent writes a storyboard and sends
you a link; you watch the live preview, leave notes, and approve; the video is made for you. Plus the writing skills:
brand brief, post writer, grader, hooks, repurpose and scheduling.

![100 looks from one take: effects, themes, filters, captions, text, 3D, charts, app UI, transitions and finished reels](gallery/showcase/showcase-16x9.jpg)

<table>
<tr>
<td><video src="https://github.com/user-attachments/assets/149e3696-3a25-4556-acd2-c43e0c1fb3ca" controls></video></td>
<td><video src="https://github.com/user-attachments/assets/f262ba4e-1462-467f-b69c-c5422015d6f6" controls></video></td>
<td><video src="https://github.com/user-attachments/assets/91ab3a73-bae9-485a-a6c3-ada4370a9d89" controls></video></td>
</tr>
<tr>
<td>One raw take, edited by Claude</td>
<td>20 effects from the library</td>
<td>Faceless: a script, a free voice and a narrator</td>
</tr>
</table>

Everything is in this repository: the library (themes, pieces, effects, transitions and sounds), the pipeline that
makes the video, the storyboard format and its checks, the templates and the skills, with a web app and a server your
agent connects to. It runs on your own computer; nothing is uploaded anywhere.

## Install

Officially supported: Claude Code, ChatGPT desktop, ChatGPT Codex, Cursor, Gemini CLI and GitHub Copilot. It works with
any other AI agent too.

To install it, just tell your AI agent:

```text
setup https://github.com/blotato/contentskills
```

It downloads this folder, checks what is installed, sets everything up, starts it, connects itself, and tells you when
to open `http://localhost:3000`. You do not type any commands. There is no account to create and nothing to sign in to:
it runs on your computer.

Already have the folder? Open it in your agent and say `set me up`.

**Lite install** (about 1 GB instead of about 2.5 GB), for videos from a topic or script in the built-in voice. It
leaves out the gallery and example videos and the tools for editing your own clips or using your own voice recording; a
normal setup adds them later:

```text
setup lite https://github.com/blotato/contentskills
```

As a Claude Code plugin: `/plugin marketplace add blotato/contentskills`, then
`/plugin install contentskills --marketplace blotato/contentskills`, then say `set up contentskills`.

**Requirements**

| Tool | Version | Used for |
| --- | --- | --- |
| [Node.js](https://nodejs.org) | 22 or newer | Everything here |
| [FFmpeg](https://ffmpeg.org) | any recent | Cutting, combining and checking videos |
| [uv](https://docs.astral.sh/uv/) | any recent | The Python environments for the local voice and transcription |

Setup checks for all three and says exactly how to install what is missing. To install them yourself, see
[Windows, macOS and Linux](docs/GUIDE.md#windows-macos-and-linux) in the guide.

**Optional**

| Tool | Used for | Install |
| --- | --- | --- |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Downloading a reference video from a public link, for "reverse engineer this reel" and "copy this style". Not needed when you drop the video file into the chat, which always works. Links that need a sign-in (most Instagram and TikTok links) fail even with it: save the video and drop the file instead. | macOS `brew install yt-dlp`, Windows `winget install yt-dlp.yt-dlp`, Linux `uv tool install yt-dlp` |

Setup tells you if it is missing and carries on without it.

> [!TIP]
> **That is all you need. You do not set up Supabase, Redis or Docker, and you do not create any account or key.**
> On your own computer the database, the file storage and the job queue are built in: your videos and settings are
> kept in the `.data/` folder here. Supabase and Redis are only for hosting ContentSkills for other people: see
> [Host it or make it your own](#host-it-or-make-it-your-own).

> [!NOTE]
> Until setup has run, the videos in `gallery/` and `examples/` are small Git LFS placeholder files and will not play.
> You do not need git-lfs installed: setup downloads the real files.

Without an AI agent, run these in the folder instead:

```text
npm run setup
npm start
```

`npm start` runs everything in one window and prints the address to open and the one line that connects an agent.

## How to use it

1. Ask your agent for a video: "make a 30-second video about …", or give it a clip of yourself talking.
2. It writes a storyboard and sends you a link. Watch the live preview, leave notes on anything you want changed.
3. Press **Approve and make the video**. Only you can; your agent cannot approve for you.
4. Watch the video on the same page, leave notes, and your agent re-makes just the parts you asked about.

Give your agent a file's path, or drag the video into the chat, when a prompt needs one.

| To | Say |
| --- | --- |
| Write a script | `write a 30-second script about Claude Code` |
| Make a video | `make a face