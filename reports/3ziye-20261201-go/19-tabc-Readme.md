<p align="center">
  <img src="docs/img/mark.svg" width="64" height="64" alt="" />
</p>

<h1 align="center">tabc</h1>

<p align="center">
  <b>Run containers in a browser tab.</b>
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#use">Use</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#hacking">Hacking</a> ·
  <a href="docs/design.md">Design</a>
</p>

<p align="center">
  <a href="https://github.com/fzakaria/tabc/actions/workflows/ci.yml"><img src="https://github.com/fzakaria/tabc/actions/workflows/ci.yml/badge.svg?branch=main" alt="ci" /></a>
</p>

tabc is an OCI runtime, like runc. Where runc starts your container as
a Linux process, tabc starts headless Chromium and boots the container
inside a tab, on a Linux kernel compiled to WebAssembly. The tab is the
sandbox.

<p align="center"><a href="docs/img/demo.webp"><img src="docs/img/demo.webp" width="560" alt="docker run with the tabc runtime on Linux, then tabc run on a Mac with no VM running"></a></p>

```console
$ docker run --rm --runtime tabc --platform linux/arm64 alpine uname -sm
Linux aarch64
```

tabc needs no Linux underneath, so it works on a Mac or on Windows
without a VM.
With `--open` the container runs in a tab of your own browser, and
what you type in the tab or in the terminal shows in both:

```console
$ tabc run -it --open -p 8123:80 nginx:alpine sh
```

<p align="center"><a href="docs/img/tab.webp"><img src="docs/img/tab.webp" width="480" alt="A terminal above a Chromium window. A tab opens, boots Linux and shows a shell; commands typed in the tab and in the terminal appear in both. nginx starts in the container and a second tab loads its page from localhost:8123."></a></p>

Compose works too, through `tocker`, tabc's stand-in for the `docker`
command. Every service is started in their own tab:

```console
$ tocker compose up
```

<p align="center"><a href="docs/img/compose.webp"><img src="docs/img/compose.webp" width="480" alt="A terminal runs tocker compose up; a Chromium window under it shows a pane per service, Redis starting in one and a web server in the other. A second tab loads the web service and its count goes up."></a></p>

## Install

With Nix, on Linux or an Apple Silicon Mac:

```console
$ nix run github:fzakaria/tabc -- run alpine echo hi
hi
```

Without Nix, each [release] has an archive for Linux, for a Mac and
for Windows, x86-64 and arm64:

```console
$ curl -L https://github.com/fzakaria/tabc/releases/latest/download/tabc-linux-amd64.tar.gz | tar -xz
$ ./tabc-linux-amd64/tabc run alpine echo hi
hi
```

On Windows 10 or later, in PowerShell:

```console
> curl.exe -LO https://github.com/fzakaria/tabc/releases/latest/download/tabc-windows-amd64.zip
> tar -xf tabc-windows-amd64.zip
> .\tabc-windows-amd64\tabc.exe run alpine echo hi
hi
```

A release's tabc uses the Chrome or Chromium you have installed, and
`tocker` the `docker` command line you have installed.

tabc is one file, and `tocker` is the same file under another name. On
Linux the Nix package brings its own Chromium. On a Mac tabc looks for
Chrome in `/Applications`. On Windows tabc looks for Chrome, then
Chromium, then Edge, where each installs itself, and `tocker` is a
command file beside `tabc.exe`. `TABC_CHROMIUM` names another browser
on any of them. With `--open` the container runs in the browser you
already have.

A volume on Windows (`-v C:\work:/work`) reads the way a Windows
directory reads in a container under Docker: every file is root's,
with one mode, and `chmod` changes nothing. [docs/design.md](docs/design.md#windows)
has the rest.

## Use

### On its own

tabc pulls the image and runs it. The flags are the ones you know from
`docker run`.

```console
$ tabc run python:3.13-alpine python -c 'print(6 * 7)'
42
$ echo hello | tabc run -i alpine tr a-z A-Z
HELLO
$ tabc run -p 8080:80 nginx:alpine          # then curl localhost:8080
$ tabc run -v "$PWD":/work -w /work alpine ls
```

| flag                   | what it does                                  |
| ---------------------- | --------------------------------------------- |
| `-i`, `-t`             | keep stdin open, give the program a terminal  |
| `-e`, `-w`, `-u`, `-m` | environment, directory, user, memory          |
| `--cpus`               | how many CPUs the guest has, 2 is the default |
| `-p host:container`    | publish a port, on loopback by default        |
| `-v dir:/path[:ro]`    | mount a directory, live and writable          |
| `--name`, `--network`  | let containers find each other by name        |
| `--network-alias`      | one more name on the container's networks     |
| `--open`, `--link`     | run in your own browser instead of headless   |

### In your browser

```console
$ tabc run -it --open alpine sh
```

The container opens as a tab you can see, with a terminal in it. Type
in the tab or in the terminal you started it from; each shows the
other. `--link` prints the address and waits for you to open it.

### Save a container, and s