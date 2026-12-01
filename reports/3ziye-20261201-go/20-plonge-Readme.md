# Plonge

Developer tools and coding agents fill a disk with caches.
Each project gets its own `node_modules`, `.build`, `DerivedData`, `target`, or `.venv`, 
and each agent worktree gets another copy.
Or else, package managers squirrel away shared caches in various places.

When the disk is full, you need space **now**.
And that's a bad time to delete folders by hand.
That folder that looks disposable? 
Whoops! That actually had work that hadn't been pushed anywhere yet.

Plonge finds disposable caches around your system
for you or your agent to _plonge_ away.
In projects, it deletes only directories that match its rules and pass its Git checks.
For shared caches, it runs each tool's cleanup command or a specific built-in rule.
See [What Plonge covers](docs/coverage.md) for supported tools and known gaps.

## Install

With Homebrew:

```console
brew install mattt/tap/plonge
```

With mise, through its `github` or `go` backend:

```console
mise use -g github:mattt/plonge
mise use -g go:github.com/mattt/plonge/cmd/plonge@latest
```

With Go 1.26 or later:

```console
go install github.com/mattt/plonge/cmd/plonge@latest
```

The [releases page](https://github.com/mattt/plonge/releases)
also has archives for macOS and Linux, on amd64 and arm64.

Project scans need Git on `PATH`.
Global cleanup needs the tool named by each rule.
The `disk` command supports macOS and Linux.

## Find caches

```console
plonge scan
```

`scan` lists each cache with its size, project, last activity, and rule.
A cache is a directory that matches a rule, such as `node_modules` or `.venv`.
Some rules also require a project file:
`target`, for example, must be beside `Cargo.toml` or `pom.xml`.
A match enters the totals only if it passes the Git checks described below.

By default, Plonge finds projects from mise's record of the config files it has loaded,
so a project appears only after mise has loaded a config file in it.
To scan a project that mise has not seen, name it with `--root`.
Add `--no-mise` to leave out mise's record and scan only the roots you name:

```console
plonge scan --root ~/code/app
plonge scan --no-mise --root .
```

`--root` can be repeated, and `clean` takes both options too.
A root must be inside a Git work tree.
Plonge skips a root outside one,
lists it in the `scan` and `clean` reports with the reason,
and does not search a parent folder for repositories.
The report calls each root a project.

## Delete project caches

```console
plonge clean
plonge clean --apply
```

`clean` lists the caches that it would delete, and `--apply` deletes them.
Use the same options for both runs.
`scan` and `clean` both print JSON with `--json`.

By default, only caches in quiet projects qualify.
A quiet project has a known last activity time at least 24 hours old;
`quiet_hours` in your rules file changes that period.
Activity is the newest time in the root's Git HEAD log
and its Claude Code transcripts.
Uncommitted edits and builds do not update it,
so a quiet status does not prove that a project is unused.
A project with more recent or unknown activity is active.
`--include-active` also selects active projects,
and `--min-size 100MiB` skips caches smaller than 100 MiB.
Projects that the agent status check reports as busy stay excluded,
even with `--include-active`, and a failed status check blocks project cleanup.
A busy project has a Paseo agent with the status `running` or `initializing`.
The check fails when `paseo` is on PATH but `paseo ls` fails,
when it lists an entry that is not an object with a known status
(`initializing`, `running`, `idle`, `error`, or `closed`),
or when a running or initializing agent has no working directory.

Plonge also refuses a cache that a running process uses,
such as a `.venv` that a service runs from,
because the HEAD log and transcripts do not show a long-running service.
A process uses a cache when it has a file open or a library mapped under it,
works in it, runs an executable from it, or names a path in it on its command line.
`--include-active` does not override this check.
The report names the process:

```console
Refused ~/code/app/.venv: in use by python3.12 (PID 4312), whose command line names bin/python
```

On macOS, Plonge runs `lsof` and `ps` once for each scan;
on Linux, it reads `/proc`.
If it cannot list the processes, every project counts as busy.
The check does not see a service that is stopped when Plonge runs,
a timer or cron job, or a process that starts after the last check.
The [rule reference](docs/rules.md#caches-that-a-running-process-uses)
describes what the check can miss.

Before each deletion, Plonge checks again that no process uses the cache,
and that the path is still a directory,
is not a symlink, is inside its root, is ignored by Git,
and contains no tracked files.
It also refuses a directory that holds an entry that its rule protects;
the Mix `_build` rule, for example, protects releases and dependency sources.
Plonge skips a path that does not pass, or r