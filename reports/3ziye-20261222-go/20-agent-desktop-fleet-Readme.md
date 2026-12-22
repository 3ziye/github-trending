# adf: a fleet of desktops for AI agents

**Your AI agents each get a real Linux desktop, ready in about a second, and you watch them all
work live.**

https://github.com/user-attachments/assets/2ab670bf-780c-468c-a540-9e14d5c19c3b

adf runs many lightweight, sandboxed Linux desktops side by side on your own computer, gives any
agent the tools to use them over MCP, and puts every screen on one live console where you can step
in. adf is infrastructure only: desktop lifecycle, computer-use tools and a console. Bring your
own agent.

> **What's new in v0.2.1:** give each desktop a [title and a description](#titles-and-ids) that
> people see in the console, and let adf pick its ID. v0.2.0 added the choice of OS (Debian with
> Firefox, or Ubuntu 26.04 with Google Chrome) and browser control for recorders. See the
> [changelog](CHANGELOG.md).

- **Many desktops in parallel.** Each desktop is a [smolvm](https://github.com/smol-machines/smolvm)
  microVM with a 1280x800 screen, copied from a running template: it starts in about a second,
  shares the template's memory until it changes it, and idles at 0.1% of one core.
- **[Debian, or Ubuntu with Chrome](#choose-the-os).** Debian with Firefox by default, or Ubuntu
  26.04 with Xfce and Google Chrome with `--os ubuntu`.
- **[Watch and take over](#watch-and-take-over-the-console).** One page shows every desktop live
  with the latest agent action. Press "Take control" for a login, a captcha or a payment, then
  hand it back.
- **[Save a desktop, restore it anywhere](#save-a-desktop-and-restore-it-anywhere).** `adf save`
  puts a desktop, memory and open windows included, in one file that `adf restore` continues here
  or on another computer.
- **[Browser control for recorders](#browser-control-for-recorders-webdriver-bidi).** Ask for a
  WebDriver BiDi URL and record a desktop's network requests and console messages from your own
  program.
- **[Works with any MCP agent](#use-with-your-coding-agent).** A Claude Code plugin, plus a skill
  and MCP setup for Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode and more.
- **[Cua compatible](#coming-from-cua-cloud).** `adf cua-server` serves the Cua Cloud API, so Cua
  code runs on adf desktops after changing a few environment variables.

Status: early development. Tested on macOS (Apple silicon) and Linux (KVM).

> **Want AI agents to test your app?** I'm looking for a few teams to set this up with: agents
> test your web or desktop app on adf desktops from test cases written in plain English, and
> report each bug with steps and screenshots.
> [Book a 20-minute call](https://calendly.com/shivammittal2124/meeting-with-shivam).

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/CodeGeek04/agent-desktop-fleet/main/install.sh | sh
```

The script installs `adf` to `~/.local/bin` (it checks the published SHA-256) and installs smolvm
if it is missing. Or with Homebrew:

```sh
brew tap CodeGeek04/adf https://github.com/CodeGeek04/agent-desktop-fleet
brew install CodeGeek04/adf/adf
```

Supported: Apple silicon Macs, and Linux on x86_64 or arm64 with KVM (bare metal, or a cloud VM
with nested virtualization). The binaries are not notarized; installs through the script or
Homebrew are not quarantined, but if you download an archive in a browser, clear the quarantine
flag with `xattr -d com.apple.quarantine adf`.

## Quick start

```sh
adf doctor                    # checks smolvm and hardware virtualization
adf init                      # gets the Debian template ready (downloads a prebuilt image once)
adf create a b                # two Debian desktops with Firefox
adf create shop --os ubuntu   # an Ubuntu desktop with Google Chrome; adf os lists the choices
adf edit shop --title "Checkout test, user 2"   # a title for people; the name stays its ID
adf key a ctrl+l && adf type a "example.com" && adf key a Return
adf screenshot a              # writes a.png
adf console                   # watch them all live in your browser
adf rm a b shop
```

## Choose the OS

| `--os` | Desktop | Browser |
|---|---|---|
| `debian` (default) | Debian 13, openbox | Firefox ESR |
| `ubuntu` | Ubuntu 26.04, Xfce | Google Chrome |

Pass `--os` to `adf create` or `adf init`, `os` to the MCP tool `create_desktop` or to a Cua
create request, or pick it in the console, which marks each desktop with an OS badge. `adf os`
lists the choices with the state of each template, and `adf ls` shows each desktop's OS.

- **One template per OS.** The first desktop of an OS builds its template, which takes a few
  minutes (the first Ubuntu build took 4 min 48 s on an Apple M5); `adf init --os ubuntu` does it
  ahead of time. The Ubuntu template starts from a prebuilt image (`image-ubuntu-v1`), and adf
  installs Google Chrome on your computer as it finishes the template, because Chrome may not be
  redistributed in a published image.
- **Fast after that.** On an Apple M5 an Ubuntu desktop took 0.7 to 6 s from a running template.
  The Debian template