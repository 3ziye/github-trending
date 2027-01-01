<p align="center">
  <img src="site/shared/icons/columns-light.png" alt="" width="96" height="96">
</p>

<h1 align="center">OpenBoard</h1>

<p align="center"><b>Plan. Organize. Execute.</b><br>
A small, native project manager for one person on macOS, Windows, and Linux, with room for your AI agents.</p>

<p align="center">
  <a href="https://github.com/igorsyrbu/openboard/releases/latest/download/OpenBoard.dmg">Download for Mac</a> ·
  <a href="https://github.com/igorsyrbu/openboard/releases/latest/download/OpenBoard-windows-x64.zip">Windows x64</a> ·
  <a href="https://github.com/igorsyrbu/openboard/releases/latest/download/OpenBoard-windows-arm64.zip">Windows ARM64</a> ·
  <a href="https://github.com/igorsyrbu/openboard/releases/latest/download/OpenBoard-linux-x86_64.tar.gz">Linux x86_64</a> ·
  <a href="#build-from-source">Build for Mac</a> ·
  <a href="https://igorsyrbu.github.io/openboard/">Website</a>
</p>

<p align="center"><img src="site/shared/shots/readme-board.webp" alt="OpenBoard: a project's board in Kanban, with its modules and labels in the sidebar on a lavender theme." width="900"></p>

No accounts, no cloud, no seats. Your data stays on your computer, in a database with your attached
files beside it, and you can export the board as JSON whenever you like.

## Features

The screenshots and shortcuts below show the Mac app. See [feature parity](FEATURE_PARITY.md)
for the Windows and Linux shortcuts and differences between apps.

- **Kanban or List.** Backlog as the first column, your own lanes after it. Drag a card and the
lane makes room; ⌘] and ⌘[ move it a lane, ⌘↩ marks it done.
- **Work items** with ids like `WEB-12`, four types, five priorities, colored labels, due dates,
modules, and notes. Click a title to rename it in place (⇧⌘R).
- **Task panel** beside the board with Details and **History**: every change to a work item, one
entry per change, what it was and what it became, with the time.
- **Projects as spaces.** The sidebar shows one project at a time: Overview, Board, Modules,
and Labels, then pins and folding sections. Swipe two fingers, or press the mouse's back and
forward buttons, to change project (⌥⌘→, ⌃1–⌃9) and the window takes its colors.
- **A theme per project**: up to three colors, a light or dark sidebar, transparency, and grain,
with an SF Symbol or any emoji as its icon (⇧⌘T, ⌃⌘I).
- **Home** (⌘0): the work of every project, as Day, Week, Focus, or Cards. Each project's
**Overview** shows how it's going, as Tiles, Map, Story, or Cards.
- **⌘K** searches every project (titles, ids, notes, labels, modules; words in any order, any
language), finds settings, and runs commands.
- **Window**: ⌘S hides the sidebar and the window buttons with it, and it peeks in from the left
edge; the sidebar resizes by its edge; the page sits in a frame on the theme (⌥⌘F). Liquid Glass
on macOS 26, or solid: one setting for the interface, one for cards.
- **Git commits**: link a local working tree in Project Settings, then enter a commit ID on a
task. Git supplies its full hash and exact committer timestamp, including timezone. The UI
shows seven characters; Copy Full Commit ID (⌥⌘C) copies the full hash. The timestamp is
read-only and right-aligned. The card shows Completed, Committed, and Commit ID with
matching property-row separators; dates use `dd MMM yyyy HH:mm` in the local timezone.
Click the ID to copy the full hash; right-click to change it.
Hide the commit date with ⌥⌘D. Settings > General > Open commits in selects OpenBoard,
GitHub, or GitNav (requires its commit-link handler). Creation and update timestamps
remain in History. Agents use
`openboard repository WEB /path/to/repo` and `--commit-id abc1234` (`--no-commit-id` unlinks).
JSON export retains resolved commits; repository paths stay local to this machine.
- **Attachments**: drop files on a work item, up to 100 MB each. All three apps have them.
- **Archive** work items: off the board and out of search, history kept, back in a click.
- **Your data**: one SQLite file with your attachments beside it, export everything or one project as JSON (⇧⌘E, ⌥⌘E), import
merged or replacing (⇧⌘I), and a daily backup with your attachments.
- **Languages**: English, Brazilian Portuguese, Ukrainian, and Vietnamese; Windows also has Arabic,
Spanish, and Simplified Chinese. Follow the system or choose one in Settings.
- **Settings**: light, dark, or system; accent color; card density and what cards show; ten app
icons in black and white.
- **Agents**: the `openboard` command and its MCP server let Claude, Codex, or any agent list,
add, edit, move, and archive work items, log time, and claim one so two agents never take the same item;
cards show which agent holds it. The app shows each change within a second. See
[AGENTS.md](AGENTS.md).
- **Connectors** link boards to other tools and devices: see the [list](#connectors).
- **Keyboard first**: use the command bar to find actions and shortcuts.

Try it with test data: File › Import… and pick