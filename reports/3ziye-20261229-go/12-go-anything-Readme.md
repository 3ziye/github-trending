<p align="center">
  <img src="docs/assets/gondalf.png" width="160" alt="Gondalf, the Go Anything gopher wizard">
</p>

<h1 align="center">Go Anything</h1>

<p align="center">
<a href="https://pkg.go.dev/github.com/boracomet/go-anything"><img src="https://img.shields.io/github/go-mod/go-version/boracomet/go-anything?style=flat&colorA=111111&colorB=00ADD8&label=go" alt="Go version"></a>
<a href="https://github.com/boracomet/go-anything/stargazers"><img src="https://img.shields.io/github/stars/boracomet/go-anything?style=flat&colorA=111111&colorB=00ADD8&label=stars" alt="GitHub stars"></a>
<a href="#license"><img src="https://img.shields.io/badge/license-MIT-111111?style=flat&colorA=111111&colorB=00ADD8" alt="MIT license"></a>
</p>

<p align="center">
Migrate your app to Go, and check it still behaves the same.
</p>

<p align="center"><i>"You shall not pass... until <code>gate</code> does."</i><br>Gondalf the Gopher</p>

<p align="center"><b>Documentation:</b> <a href="docs/how-it-works.md">docs/how-it-works.md</a> · <b>Roadmap:</b> <a href="ROADMAP.md">ROADMAP.md</a> · <b>Changes:</b> <a href="CHANGELOG.md">CHANGELOG.md</a></p>

<p align="center"><a href="docs/README_TR.md">Türkçe</a> · <a href="docs/README_DE.md">Deutsch</a> · <a href="docs/README_ES.md">Español</a> · <a href="docs/README_FR.md">Français</a> · <a href="docs/README_PT.md">Português</a> · <a href="docs/README_IT.md">Italiano</a> · <a href="docs/README_NL.md">Nederlands</a> · <a href="docs/README_PL.md">Polski</a> · <a href="docs/README_RU.md">Русский</a> · <a href="docs/README_UK.md">Українська</a> · <a href="docs/README_AR.md">العربية</a> · <a href="docs/README_HI.md">हिन्दी</a> · <a href="docs/README_JA.md">日本語</a> · <a href="docs/README_KO.md">한국어</a> · <a href="docs/README_ZH.md">简体中文</a></p>

<p align="center">A Go port of <a href="https://github.com/erkamyaman/rust-anything">rust-anything</a> by Erkam Yaman.</p>

> [!TIP]
> **New: Laravel → Laravel Go.** Move a Laravel app to the official [Laravel Go](https://github.com/laravel/go)
> framework route by route, every response checked against the running PHP app. See
> [Laravel → Laravel Go](#laravel--laravel-go).

> [!NOTE]
> Go Anything is being built. This README describes the whole design; [docs/STATUS.md](docs/STATUS.md) says which commands run today.

## Quick start

Paste this into your coding agent:

```text
Install Go Anything with go install github.com/boracomet/go-anything/cmd/go-anything@latest, then run go-anything setup. Run go-anything go -- <slow command of this app> and finish the port until go-anything gate passes.
```

Or install it yourself, then run `go-anything setup` (adds it to Claude Code, Codex, Cursor, Gemini
CLI, OpenCode and VS Code) and `go-anything doctor` (checks the runtimes your original needs, with the fix for each).

## Install

```sh
go install github.com/boracomet/go-anything/cmd/go-anything@latest   # needs Go 1.25+ and a C compiler
export PATH="$(go env GOPATH)/bin:$PATH"   # if go-anything is then "command not found"
```

The [releases page](https://github.com/boracomet/go-anything/releases) has binaries for macOS (arm64,
x64), Linux (arm64, x64, glibc 2.35+) and Windows (x64), `.deb` and `.rpm` packages, and `SHA256SUMS`. With Nix: `nix run github:boracomet/go-anything` (the flake has not been built with Nix yet).

With Homebrew (macOS, Linux):

```sh
brew install boracomet/tap/go-anything
```

With Scoop (Windows):

```sh
scoop bucket add boracomet https://github.com/boracomet/scoop-bucket
scoop install go-anything
```

npm (`npm install -g go-anything`) is **not live yet**: npm refused the first publish, and until it
accepts one that command fails.

Every channel, what each needs and what has been checked: [docs/install.md](docs/install.md).

> [!WARNING]
> Recording runs the original's real code. Work on a copy, and point a server at a test database.
> `record --sandbox` runs it with no network, the repository read-only and a CPU limit
> (sandbox-exec on macOS, bubblewrap on Linux); without the flag there is no sandbox. What has been run
> on which system is in [STATUS](docs/STATUS.md).

> [!TIP]
> **Agents:** read [skills/go-anything/SKILL.md](skills/go-anything/SKILL.md) for the install steps, every command and the porting workflow.

## How it works

**What counts as done.** Behavior, not your tests. `record` runs the original on generated and given inputs and saves what each call returns, throws and prints. A port is done when `gate` passes: every recorded case matches (an error must have the original's type; its message text is not compared), and gofmt, `go vet`, `go test`, the `unsafe` and cgo check, the stub check and the check for recorded answers pasted into the port all pass. Your own tests run too.

**Your tests become cases.** `record --from-tests -- npx jest` (or `pytest`) runs the original's own suite and records the calls it makes to the unit. `--pin-clock` fixes the clock and random numbers on both sides (TS/JS and Python, through