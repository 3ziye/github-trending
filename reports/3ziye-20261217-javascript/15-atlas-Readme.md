# Atlas

**See a codebase as boxes you open in place, and see what changed.**

Atlas is a Claude Code plugin. Run `/atlas` in a repo. Claude reads the code and groups it by what it *does*,
then a builder adds the facts (real imports, database tables, outside services, git history). The result is a
single interactive page: the app as one box, which opens into frontend / backend / database, then meaningful
groups, then files.

![Opening the app, then the server, then one group](docs/drill.gif)

## What you can do

**Drill down.** Double-click a box to open it in place. Arrows attach to the deepest open box, and arrows
leaving an open box merge at a gateway dot on its border, labelled with how they talk (HTTPS, SQL, actions).
Hover for one line about any box. Drag boxes wherever you like; Atlas remembers where you put them.

**See the database.** The datastore holds the real tables: columns, primary and foreign keys, and arrows from
the code that uses each table. Reads Drizzle, JPA `@Entity`, SQL `CREATE TABLE` and Prisma.
Rust code links to its tables through SeaORM `table_name` and SQL in strings.

![Database box with tables and foreign keys](docs/tables.png)

**See what changed.** A timeline of recent commits runs along the bottom. Pick a commit, or drag across several,
and the boxes that changed light up with `+added −removed` counts, brighter for bigger changes. New arrows show
in green, removed ones dashed. "Open changes" opens just the boxes needed to show the changed files.

![Picking a commit, opening the changes, reading a diff](docs/history.gif)

![A range of five commits, one level open](docs/range.png)

**See what Claude did.** With the plugin installed, every Claude turn that changes code becomes a mark on a
second, purple row above the commits, labelled with what you asked. Pick one (or drag across several) to see what
Claude touched, including work that isn't committed yet, edits made from the shell, and new arrows. The page
rebuilds itself after each turn. Your prompts stay inside `.git/atlas/`, so they're never committed or pushed.

**Read the diff when you want it.** Diffs stay hidden until you ask. Double-click a changed file to see its diff,
then open it in your editor at the changed line (VS Code by default; set `editorUrl` in the model), copy the
`git` command, or ask Claude about it. `"editorUrl": ""` hides that button and keeps your local path out of the page.

![Diff card for one file](docs/diff.png)

**Ask Claude.** Right-click any box: *Explain this*, *How does it connect?*, *What's risky here?*, or your own
question. On changed boxes: *Explain this change*. Claude reads the code under the box you ask about, within limits: about 60 KB per
question (whole files for the most connected, outlines for the rest), with secret-looking values masked. Anyone you
share the page with can read that code too. Build with `--no-source` to leave it out. Asking inside the page works when it's published as a
Claude artifact (`/atlas` does this for you); anywhere else, "Copy for Claude Code" gives you a prompt to paste.

**Keep it local.** `/atlas` publishes the page as a private Claude artifact. The published copy holds the code for Ask,
the diffs and your prompts on the Claude row, but never your local folder path. To keep everything on your machine, run
`/atlas local` or set `"publish": false` in `.atlas/model.json`: you get the path to `atlas.html` instead.

## Install

```
/plugin marketplace add papapitufo/atlas
/plugin install atlas@atlas
```

Then run `/atlas` in any repo (JS/TS, Java/Kotlin/Groovy, Python, C/C++, Go, Rust, Salesforce Apex and LWC). Run it again later to refresh the map and history.

Installing the plugin also turns on the Claude row. Start a new session afterwards, because hooks load when a
session starts. From then on, each turn that changes code in a repo with an atlas (`.atlas/model.json`) is
recorded, and the local `atlas.html` rebuilds itself. Repos without an atlas are ignored, and so is a cloned repo
that ships its own `.atlas/model.json`, until you run `/atlas` in it yourself. To update the published copy, run
`/atlas` again.

To stop recording turns, set `"turns": false` in `.atlas/model.json` (for everyone who uses the repo), or run
`git config atlas.turns false` in one clone (add `--global` for every repo). Plugin updates keep the setting. The page
then shows no turns and still rebuilds when HEAD moves. Turns already recorded stay in `.git` until you delete them:
`rm .git/atlas/turns.jsonl` and
`git for-each-ref --format='delete %(refname)' refs/atlas/turns | git update-ref --stdin`.

**From a local clone.** Point Claude Code at the folder instead:

```
git clone https://github.com/papapitufo/atlas ~/atlas
/plugin marketplace add ~/atlas
/plugin install atlas@atlas
```

**Skill only, without the plugin.** You can link `skills/atlas` into `~/.claude/skills/atlas` instead. You get
`/atlas` but no hooks, so add them yourself with `/hooks`, or in `~/.claude/settings.jso