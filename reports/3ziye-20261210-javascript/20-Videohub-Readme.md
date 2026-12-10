# VideoHub

**A local studio for videos that your coding agent writes as code: plan, preview, notes and renders in one window.**
Ask Claude Code, Codex or OpenCode for a video. The agent builds the film as a web page that draws every frame in code. VideoHub shows you its plan as scene cards, plays the film straight from its code (no render), lets you draw on frames and leave notes, and hands everything back to the agent with a click: no copying text between windows. When you are happy, the render queue makes the video while the computer stays usable, and later fixes re-render only the seconds that changed.

> **Windows 10/11, Linux and macOS; Claude Code, Codex or OpenCode. Linux and macOS are new, not yet tested on real machines.** See [platform support](docs/PLATFORMS.md) for feature limits and the remaining hardware checks.

![Reviewing a film: live preview, a drawn note on the frame, the notes list](docs/screenshots/review-notes.png)

## How it works
1. **Ask** your agent for a video in its own window (the first request is always typed there).
2. **Plan (only if you ask for one).** Say "show me the plan first" and the agent writes it as scene cards (`hub_plan`) on the film's **Plan** tab, where you approve it or leave a note on a scene. Otherwise it goes straight to building.
3. **Build and preview.** The agent builds the film and opens it in the **live preview** (`hub_live`). It plays from its code, frame-accurate, with its sound; when the code changes, the preview reloads itself.
4. **Notes.** Click or draw on any frame, type what is wrong and press **Send to agent**. Questions the agent asks (`hub_ask`) show up as cards you answer with a click.
5. **The agent waits for you.** Instead of ending its turn, the agent calls `hub_wait`, which returns the moment you send notes, answer a question or approve something. It fixes the code, marks the notes fixed and waits again; the preview updates in place.
6. **Render** only when you ask: one render at a time, with CPU/RAM protection. Later renders redo only the chunks your notes touched.

If no agent is waiting, **Send to agent** keeps your notes for its next `hub_wait`, and **Copy as message** still gives you a short text to paste into its chat.

## One window
The rail on the left holds every page; a film opens as tabs.

- **Films** — every film in your watched folders: a live cover drawn from the code, status, notes, disk use, and a mark when an agent is working on it.
- **A film: Review, Plan, Files** — *Review* is the player with the notes beside it: frame steps, ranges, a timeline with narration, scenes and sound stems, drawing tools, and **Check fixes**, a tour of the notes your agent marked fixed with before and after. *Plan* shows the scene cards with their state (planned, ready to watch, approved); approve a scene or the whole plan, or leave a note on one scene. *Files* groups the film folder into source, voice and sound, images and models, renders, big generated folders and leftovers, with sizes, a "changed recently" filter and the film's tidy-up. *Film details* keeps versions and the note history.
- **Now** — what is running right now: agent sessions that are working, waiting for you or finished recently (title, film, current step and steps done, time spent, an estimate when there is enough to go on, last action, skills used), and the render queue with its real remaining time.
- **Skills** — the skills in your agents' skill folders (Claude Code, Codex, OpenCode and the shared `~/.agents/skills`): which agents have each one, its files, `SKILL.md` rendered, and the films that used it. Read-only.
- **Renders** — the queue and recent renders: progress, ETA, Slow down / Normal speed / Stop, the render dialog (size, fps, workers, encoder) and a copy to any folder.
- **Cleanup** — first the **films with leftovers**: every film with something to free, most space first, with a tick box each (films marked approved / published / done / archived, and films that look finished — a final video and no change for 7 days — are badged and ticked) and one combined review before anything moves; a film is marked approved once it was tidied. Then what can safely go in every film (old chunks, silent copies, browser profiles, check frames, old versions) and why. **Finish film…** (also on a film's Files tab and Film details) shows what stays, what goes to the Recycle Bin / Trash, what goes to the archive and the optional items, each with its size and reason, before anything moves; it keeps the film's code, inputs, voice-over, final mix and newest video, and counts only space that really comes back (a file with another hard link frees nothing). **Render leftovers** are also looked for by VideoHub itself: after the first scan, about 45 seconds after each finished render and every 6 hours (never while a render runs or waits, or a cleanup runs), it counts silent intermediate renders, the `film_final.mp4` copies a render script made of a version, replaced chunks, browser profile