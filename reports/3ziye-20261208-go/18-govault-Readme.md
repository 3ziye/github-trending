<p align="center">
  <img src="cmd/govault/assets/Icon.png" width="96" height="96" alt="GoVault icon">
</p>

<h1 align="center">GoVault</h1>

<p align="center">
  A small, fast, native desktop client for <a href="https://github.com/dani-garcia/vaultwarden">Vaultwarden</a> and Bitwarden-compatible servers.
</p>

<p align="center">
  <a href="https://github.com/txchen/govault/releases/latest"><img src="https://img.shields.io/github/v/release/txchen/govault?label=release" alt="Latest release"></a>
  <a href="go.mod"><img src="https://img.shields.io/github/go-mod/go-version/txchen/govault" alt="Go version"></a>
  <img src="https://img.shields.io/badge/CGO-zero-2ea44f" alt="Zero CGO">
  <img src="https://img.shields.io/badge/platforms-macOS%20%7C%20Linux%20%7C%20Windows-0a84ff" alt="macOS, Linux and Windows">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/txchen/govault" alt="MIT License"></a>
</p>

<p align="center">Built with <a href="https://nsgo.dev">NSGo v0.5.0</a>.</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/vault-dark.png">
    <img src="docs/screenshots/vault-light.png" width="800" alt="GoVault main window with the sidebar, item list and item details">
  </picture>
</p>

<p align="center"><sub>Light, Dark or System appearance, chosen in Settings: <a href="docs/screenshots/vault-light.png">light</a> and <a href="docs/screenshots/vault-dark.png">dark</a>.</sub></p>

## Install

### macOS (13 or later, Apple silicon and Intel)

With [Homebrew](https://brew.sh) (recommended):

```sh
brew install --cask txchen/tap/govault
```

Or download `govault-<version>-macos-arm64.dmg` (Apple silicon) or `govault-<version>-macos-x64.dmg` (Intel) from [Releases](https://github.com/txchen/govault/releases/latest). The app is signed with a Developer ID and notarized by Apple. It updates itself; you can also choose **GoVault → Check for Updates…** at any time, even before signing in.

### Linux (x86_64 and arm64)

```sh
curl -fsSL https://raw.githubusercontent.com/txchen/govault/v0.9.6/scripts/install-linux.sh | sh
```

The script detects your distribution and installs:

- the `.pkg.tar.gz` package with `pacman` on Arch, Manjaro and EndeavourOS,
- the `.deb` package with `apt` on Debian, Ubuntu and derivatives,
- the `.AppImage` everywhere else (Fedora, openSUSE and others), with a launcher entry and icon.

Before anything is installed, the script verifies the signature on the release's `checksums.txt` with `ssh-keygen` against the GoVault release key it pins ([`scripts/release-signing-key.pub`](scripts/release-signing-key.pub)), then checks the download against it. It needs OpenSSH 8.1 or later, and installs v0.3.0 and later releases, which are signed. Options go after `sh -s --`:

| Option | Effect |
|---|---|
| `--version v0.3.0` | Install a specific release instead of the latest |
| `--appimage` | Use the AppImage on any distribution |
| `--system` | Install the AppImage for all users under `/usr/local` |
| `--uninstall` | Remove GoVault (your vault cache and settings are kept) |

For example: `curl -fsSL https://raw.githubusercontent.com/txchen/govault/v0.9.6/scripts/install-linux.sh | sh -s -- --appimage`

GoVault needs GTK 4 on Linux; the AppImage also needs FUSE 2.

### Windows (x64 and arm64)

In PowerShell:

```powershell
irm https://github.com/txchen/govault/releases/latest/download/install.ps1 | iex
```

The script picks the installer for your processor, checks its SHA-256 and installs GoVault for your user account. You can also download `govault-<version>-windows-x64-setup.exe` (or `windows-arm64-setup.exe`) from [Releases](https://github.com/txchen/govault/releases/latest) and run it.

The installer is not code-signed yet, so Windows SmartScreen may show a warning the first time you run it: choose **More info**, then **Run anyway**. GoVault updates itself; you can also choose **Check for Updates…** from the tray icon or the GoVault menu (press Alt to show the menu bar).

### Try it without a server, or build from source

You need Go (see [`go.mod`](go.mod) for the version).

```sh
git clone https://github.com/txchen/govault && cd govault
go run ./cmd/govault --demo        # built-in sample vault, separate settings, no server needed
CGO_ENABLED=0 go build ./cmd/govault
go tool nsgo build -target macos_arm64 ./cmd/govault   # macOS app bundle
```

## Command line: `gv`

GoVault includes `gv`, a command-line client that speaks the [Bitwarden CLI](https://bitwarden.com/help/cli/)'s commands, options, environment variables and output, so scripts written for `bw` work by changing the command name. It needs no display or desktop session and runs on headless servers.

```sh
gv config server https://vault.example.com
gv login you@example.com              # or: BW_CLIENTID=… BW_CLIENTSECRET=… gv login --apikey
export BW_SESSION="$(gv unlock --raw)"  # unlock once per shell
gv list items --search github
gv get password github.com
gv get