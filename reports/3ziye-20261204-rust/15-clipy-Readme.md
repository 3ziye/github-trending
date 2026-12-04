<p align="center">
	<img width="150" height="150" src=".github/assets/clipy-logo.png" alt="Clipy logo">
</p>

<h1 align="center">Clipy</h1>

<p align="center">
	The open-source, AI-native screen recorder. Let your AI agents watch any video and see your screen.
</p>

<p align="center">
	<a href="#give-your-ai-agent-eyes-in-30-seconds">Quick start</a>
	 |
	<a href="https://clipy.online/docs/clipy-local">Clipy Local docs</a>
	 |
	<a href="https://arecformat.org/spec">AREC format</a>
	 |
	<a href="https://github.com/clipy-recorder/clipy/discussions">Discussions</a>
	 |
	<a href="CONTRIBUTING.md">Contribute</a>
	 |
	<a href="https://clipy.online">Website</a>
</p>

<p align="center">
	<a href="https://www.npmjs.com/package/@clipy/cli"><img src="https://img.shields.io/npm/v/@clipy/cli?label=%40clipy%2Fcli" alt="npm"></a>
	<a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue" alt="License: Apache-2.0"></a>
	<a href="https://github.com/clipy-recorder/clipy/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22"><img src="https://img.shields.io/github/issues/clipy-recorder/clipy/good%20first%20issue?label=good%20first%20issues&color=7057ff" alt="Good first issues"></a>
	<a href="https://github.com/clipy-recorder/clipy/discussions"><img src="https://img.shields.io/github/discussions/clipy-recorder/clipy?label=discussions" alt="Discussions"></a>
</p>

<p align="center">
    <a href="https://x.com/clipysupport">X</a>
    |
    <a href="https://www.linkedin.com/company/clipyonline/">LinkedIn</a>
    |
    <a href="https://www.producthunt.com/products/clipy-2">Product Hunt</a>
    |
    <a href="https://www.facebook.com/people/Clipy/61571411081419/">Facebook</a>
    |
    <a href="https://apps.apple.com/app/clipy-screen-recorder/id6836756677">iPhone & iPad</a>
    |
    <a href="https://play.google.com/store/apps/details?id=online.clipy.android">Android</a>
</p>

<p align="center">
	<a href="https://chromewebstore.google.com/detail/clipy-screen-recorder-for/kpoeghpnpjdaglohmnemgkljahinendl"><img src=".github/assets/add-to-chrome.svg" width="400" alt="Add Clipy to Chrome, free to start"></a>
</p>

<p align="center">
	<b>Highly recommended: start with the Chrome extension.</b><br>
	It is the quickest way to get a feel for Clipy. Record a bug, share the link, and see how your team and your AI agent act on it. Free to start.
</p>

## Give your AI agent eyes in 30 seconds

In Claude Code:

```text
/plugin marketplace add clipy-recorder/clipy
/plugin install watch@clipy
```

Then hand it any video and ask:

```text
/watch https://www.youtube.com/watch?v=<id> what are the setup steps?
/watch https://www.loom.com/share/<id> list every bug the speaker points out
/watch ./demo.mov summarize this
```

No account and no login. YouTube captions and Loom transcripts are fetched on
your machine, and a video file is transcribed on your machine. Claude answers
with the timestamps behind each claim, so you can check them in seconds.
Details in [plugins/watch](plugins/watch/README.md).

### Show Claude your screen

```text
/plugin install clipy-record@clipy   # a Record with Clipy button above the prompt
/plugin install record@clipy         # the /record command
```

Press **Record with Clipy**, show Claude the bug, the design or the flow while
you talk it through, then press **Stop and send**. Claude gets what you said,
what you clicked and a screenshot of each moment that matters, and gets to
work. No prompt to write, no screenshots to paste.

The button records through **Clipy Local**, the desktop app in this
repository ([build it](#build-the-desktop-app), no account needed), or
through the [Clipy app](https://clipy.online/download) for Mac and Windows,
where `npx @clipy/cli@latest setup claude` sets everything up in one line.
Details in [plugins/clipy-record](plugins/clipy-record/README.md) and
[plugins/record](plugins/record/README.md).

<a href="https://clipy.online/video/jq4rktjwisp4"><img src=".github/assets/claude-setup-video.jpg" alt="Play the 90-second film: set up Clipy for Claude Code, then show Claude your screen with /record or the Record with Clipy button"></a>

### Codex, Cursor and any other agent

```bash
npm i -g @clipy/cli
clipy agents install codex        # or: cursor, claude
clipy context import "https://www.youtube.com/watch?v=<id>"
```

The last line writes a folder with `recording.arec`. Hand that file to any
agent that reads files, or attach it in ChatGPT, Claude or Gemini along with
its referenced screenshots and video. Gemini CLI users can install the same
`/watch` command directly: [plugins/gemini-watch](plugins/gemini-watch/README.md).

## How it works

```text
 video file, YouTube or Loom link, or your screen
        |
        v
 transcript      on your machine: Apple speech on macOS, Parakeet or Whisper
        |        elsewhere, or YouTube and Loom captions
        v
 key moments     rules on your machine: highlights, drawings, clicks, pointer
        |        rests; add 