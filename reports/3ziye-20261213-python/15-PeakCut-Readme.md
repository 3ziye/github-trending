# PeakCut

Turn long videos and live streams into captioned vertical clips, ready to post. Free and open source: run it on
your own computer or server, with your own AI key.

> **Want the full PeakCut, with nothing to install?** Use it at **[peakcut.live](https://peakcut.live)**. It runs in
> your browser, the AI is included, live streams are recorded on PeakCut's servers, and new features arrive there
> first. [Start a free trial →](https://peakcut.live)

Paste a YouTube, Twitch or Kick link (or upload a file) and PeakCut finds the moments worth clipping, cuts them to
9:16, adds word-by-word captions and a hook, and can post them to your connected accounts. It can also record a
creator's live stream and clip the highlights while the stream is still running.

## This repository or peakcut.live

This repository is the free, open-source PeakCut: you run it yourself and bring your own AI key. The web version at
[peakcut.live](https://peakcut.live) is the same idea with much more done for you.

| | Open source (this repository) | [peakcut.live](https://peakcut.live) |
|---|---|---|
| Price | Free | Free trial, then a monthly plan |
| Setup | Python, ffmpeg and a terminal | None: sign in and paste a link |
| AI | Your own key from an AI service | Included |
| Live recording | Only while your computer is on | On PeakCut's servers: your computer can be off |
| Posting to YouTube and TikTok | Make your own Google and TikTok developer apps first | Connect your account in one click |
| YouTube links YouTube blocks | Download the video and upload it | Extra routes that get the video for you |
| Newest features | Added here later, and not all of them | First, like the "follow the speaker" layout |
| Updates | Update now in the dashboard | Always the latest version |

Found PeakCut through GitHub and just want clips? [peakcut.live](https://peakcut.live) is the quickest way.

### The only official PeakCut websites

PeakCut is made by [Haziq Qasmi](https://haziqqasmi.com). The only official PeakCut websites are:

- **[peakcut.live](https://peakcut.live)**, the main site
- **[peakcut.haziqqasmi.com](https://peakcut.haziqqasmi.com)**, the older address, still in use

Any other site, app or download using the PeakCut name is not ours. Don't sign in, pay or download anything there.
Get the open-source version only from this repository: forks and copies linked elsewhere have not been checked by us.

## What it does

- **Clips from any video.** Transcribes the audio, asks an AI which moments would hold a stranger's attention, and
  renders each one with captions in one of three styles.
- **Live clipping.** Records a stream into a rolling buffer and clips as it happens, using loudness, chat activity
  and the transcript.
- **Workspaces per creator.** Channels, clip settings, posting rules and an activity log for each creator you clip.
- **Posting.** Connect YouTube, Instagram and TikTok in one click, then queue or auto-post finished clips, with
  spacing and daily caps (see [DEPLOY.md](DEPLOY.md#connecting-youtube-instagram-and-tiktok) for the one-time setup).
- **No sign-in on your own computer.** It opens straight into the dashboard. On a shared server, switch accounts on
  (`PEAKCUT_ACCOUNTS=1`) for email or Google sign-in and an admin dashboard.
- **Your own AI.** Gemini, OpenAI, Grok, Groq, OpenRouter, Claude, a local model through Ollama, or anything that
  speaks the OpenAI chat format. A working AI key is needed: without one, no clips are made.

### Buffered quality review (optional)

Off by default. Turn it on for a streamer under their settings, **How the AI decides**. Instead of reacting to
jumps and phrases, PeakCut waits for a batch of 10 to 15 minutes, looks at frames and the transcript together, and
makes at most one clip, only when two checks approve it. Many batches give no clip. It uses your own score,
length and clips-per-hour settings. It needs an AI model that can look at pictures, and sends frames of the stream
to your AI service, which usually costs more per check than words alone. The AI sees still frames, not video, so it
can miss quick or quiet moments. A moment already clipped by hand is not clipped again.

## Quick start

You need Python 3.10 or newer and `ffmpeg`. On Windows: `winget install Gyan.FFmpeg`. On a Mac: `brew install ffmpeg`.
On Linux: `sudo apt install ffmpeg`. PeakCut finds it by itself and tells you in the dashboard if it is missing.

Put PeakCut in a short folder that stays put: `C:\peakcut` on Windows, `~/peakcut` on a Mac or Linux. Not inside a
temporary folder or an AI assistant's workspace: those get cleaned up, and on Windows a folder that deep stops the
speech model from loading (Windows can't open files whose full path is over 260 characters). If an AI assistant
installs it for you, it should ask you where to put it first ([AGENTS.md](AGENTS.md) tells it to).

On Windows:

```bash
git clone <this repository> C:\peakcut
```

```bash
cd C:\peakcut
```

On a Mac or Linux:

```bash