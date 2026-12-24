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
the code that uses each table. Reads Drizzle, JPA `@Entity`, SQL `CREATE TABLE`, Prisma, and Ecto schemas and
migrations, and `CREATE TABLE` in JS and Python strings (apps that create their tables from code). Raw SQL in JS,
Python, Rust, Elixir and C# strings (`FROM loans`) links that file to the table. Rust code also links to its tables through
SeaORM `table_name`.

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

**Follow one path.** `/flow the checkout` has Claude follow one real input through the code and draw it step by
step, with what each step carries. New in 0.7.0: see [Flows](#flows-follow-one-path-through-the-code) below.

**Watch it live.** `/atlas live` (or `node skills/atlas/serve.mjs <repo>`) opens the map from a small server on your
machine. Save a file, or let Claude finish a turn, and the map rebuilds itself a moment later; the open page reloads
with the same boxes open and the same view. The server only answers this machine and only serves `.atlas/`.

**Keep it local.** `/atlas` publishes the page as a private Claude artifact. The published copy holds the code for Ask,
the diffs and your prompts on the Claude row, but never your local folder path. To keep everything on your machine, run
`/atlas local` or set `"publish": false` in `.atlas/model.json`: you get the path to `atlas.html` instead.

## Flows: follow one path through the code

The atlas shows what the code *is*. A flow shows what *happens*. Claude takes one real input (a button press, a
request, a scheduled job, a sync), follows it through the code in order, and draws every step with what it carries.
Reach for one when you need to know how a feature works end to end: before changing it, while reviewing a change that
crosses several modules, when a request ends up somewhere it shouldn't, or to show a new teammate around.

![Stepping through a flow: each numbered step lights up with its payload, then the decision's code](docs/flow.gif)

**Make one.** In Claude Code, inside a repo:

```
/flow the checkout
/flow how a scheduled post gets published
/flow the signup with "an email that's already registered"
```

Claude picks a rea