# [![Blood Browser by Context.dev](docs/assets/banner.png)](https://link.context.dev/blood)

<p align="center">
  <b>A whole browser in one 26 MB file.</b><br>
  Built for scraping and automation. Written from scratch in <a href="https://blood-lang.org">Blood</a>. No Chromium inside.
</p>

<p align="center">
  <a href="LICENSE"><img alt="MIT License" src="https://shieldcn.dev/badge/license-MIT.svg?size=xs&amp;variant=secondary"></a>
  <a href="#quickstart"><img alt="Linux and macOS" src="https://shieldcn.dev/badge/platform-Linux_%26_macOS.svg?size=xs&amp;variant=secondary"></a>
  <a href="https://blood-lang.org"><img alt="Written in Blood" src="https://shieldcn.dev/badge/written_in-Blood.svg?size=xs&amp;variant=secondary"></a>
</p>

<p align="center">
  <a href="https://link.context.dev/linkedingh"><picture><source media="(max-width: 500px)" srcset="https://shieldcn.dev/badge/Follow_us_on_LinkedIn-0A66C2.svg?size=xs&amp;fontSize=9.25&amp;font=roboto&amp;padX=3&amp;iconSize=9&amp;gap=2&amp;logoColor=fff&amp;logo=ri:FaLinkedin"><img alt="Follow us on LinkedIn" src="https://shieldcn.dev/badge/Follow_us_on_LinkedIn-0A66C2.svg?size=xs&amp;logoColor=fff&amp;logo=ri:FaLinkedin"></picture></a>
  <a href="https://link.context.dev/xgh"><picture><source media="(max-width: 500px)" srcset="https://shieldcn.dev/badge/Follow_us_on_X-000000.svg?size=xs&amp;fontSize=9.25&amp;font=roboto&amp;padX=3&amp;iconSize=9&amp;gap=2&amp;logoColor=fff&amp;logo=x"><img alt="Follow us on X" src="https://shieldcn.dev/badge/Follow_us_on_X-000000.svg?size=xs&amp;logoColor=fff&amp;logo=x"></picture></a>
  <a href="https://link.context.dev/contextgh"><picture><source media="(max-width: 500px)" srcset="https://shieldcn.dev/badge/Visit_Context.dev-2563EB.svg?size=xs&amp;fontSize=9.25&amp;font=roboto&amp;padX=3&amp;iconSize=9&amp;gap=2&amp;logoColor=fff&amp;logo=data:image/svg%2Bxml;base64%2CPHN2ZyB2aWV3Qm94PSIwIDAgNzcyLjMyIDUzMS4yIj48cGF0aCBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik0yODcuNTYsMEg3NDUuMjZBMjcuMDYsMjcuMDYsMCwwLDEsNzcyLjMyLDI3LjA2VjQ4NC43N0EyNy4wNiwyNy4wNiwwLDAsMSw3NDUuMjYsNTExLjgzSDI4NC41MUEyNC4wMSwyNC4wMSwwLDAsMSwyNjAuNSw0ODcuODJWMjcuMDZBMjcuMDYsMjcuMDYsMCwwLDEsMjg3LjU2LDBaTTI2MC41LDM1OC4yOGExNTMuNTUsMTUzLjU1LDAsMSwwLDMwNy4xLDBhMTUzLjU1LDE1My41NSwwLDEsMCwtMzA3LjEsMFoiLz48Y2lyY2xlIGN4PSIxNTMuNTUiIGN5PSIzNzcuNjQiIHI9IjE1My41NSIvPjwvc3ZnPg%3D%3D"><img alt="Visit Context.dev" src="https://shieldcn.dev/badge/Visit_Context.dev-2563EB.svg?size=xs&amp;logoColor=fff&amp;logo=data:image/svg%2Bxml;base64%2CPHN2ZyB2aWV3Qm94PSIwIDAgNzcyLjMyIDUzMS4yIj48cGF0aCBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik0yODcuNTYsMEg3NDUuMjZBMjcuMDYsMjcuMDYsMCwwLDEsNzcyLjMyLDI3LjA2VjQ4NC43N0EyNy4wNiwyNy4wNiwwLDAsMSw3NDUuMjYsNTExLjgzSDI4NC41MUEyNC4wMSwyNC4wMSwwLDAsMSwyNjAuNSw0ODcuODJWMjcuMDZBMjcuMDYsMjcuMDYsMCwwLDEsMjg3LjU2LDBaTTI2MC41LDM1OC4yOGExNTMuNTUsMTUzLjU1LDAsMSwwLDMwNy4xLDBhMTUzLjU1LDE1My41NSwwLDEsMCwtMzA3LjEsMFoiLz48Y2lyY2xlIGN4PSIxNTMuNTUiIGN5PSIzNzcuNjQiIHI9IjE1My41NSIvPjwvc3ZnPg%3D%3D"></picture></a>
</p>

<p align="center">
  <a href="#quickstart">Quickstart</a> ·
  <a href="#what-its-for">What it's for</a> ·
  <a href="#benchmarks">Benchmarks</a> ·
  <a href="#commands">Commands</a> ·
  <a href="#use-it-with-your-tools">Playwright &amp; friends</a> ·
  <a href="#docs">Docs</a>
</p>

## Quickstart

With Node, there's nothing to install at all:

```sh
npx -y @context-dot-dev/blood-browser@latest html example.com
```

**Windows x64** — Download and review [install.ps1](https://github.com/context-dot-dev/blood-browser/releases/latest/download/install.ps1) from the latest release, then run it from the download directory in x64 PowerShell.

```powershell
.\install.ps1 -AddToPath
blood-browser html example.com
```

The [Windows CLI](docs/WINDOWS.md) requires AVX2. To update, run the installer again.

**Linux and macOS**

```sh
curl -fsSL https://raw.githubusercontent.com/context-dot-dev/blood-browser/main/install.sh | sh
```

**Updates.** New Linux and macOS installs ask before updating in interactive terminals. Type `y` or `yes` to accept, or press Enter to skip. Windows starts with updates off. To opt in to automatic updates, end the installer line above with `sh -s -- --update-mode auto` or add `-UpdateMode auto` on Windows. Use `off` instead to disable updates. [Update options and pins](apps/web/content/docs/install.mdx#update-or-remove).

Open a new terminal. Grab a page's HTML, after its JavaScript has run:

```sh
blood-browser html example.com
```

Take a screenshot:

```sh
blood-browser screenshot example.com -o page.png
```

That's it. No Chrome to download, no drivers, nothing else to install. The shell installer works on Linux (x64 with AVX2, or Arm64 with Armv8.2 dot-product instructions; glibc 2.28 or newer: Ubuntu 20.04, Debian 10, RHEL 8, Amazon Linux 2023) and on Macs with Apple silicon. Armv8.0 and Armv8.1 Arm64 machines, including Raspberry Pi 4, are not supported by the released binary; source builds for those CPUs have not been verified.

Btw, since you're he