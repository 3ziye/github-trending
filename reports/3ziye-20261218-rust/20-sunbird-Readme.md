<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/sunbird-dark.svg">
  <img src=".github/assets/sunbird-light.svg" width="88" alt="">
</picture>

# Sunbird

A client modification and plugin platform for Discord Phoenix.

[sunbird.tools](https://sunbird.tools/) · [Discord](https://discord.gg/HuJbSbZctZ) · [Plugin API](crates/runtime/phoenix.d.ts) · [License](LICENSE)

</div>

Sunbird is a client modification for Discord Phoenix, Discord's native Rust client. If you know Vencord or BetterDiscord, it is the same idea for Phoenix: plugins, quality-of-life changes, custom UI, and themes, managed from settings inside the client. Bundled plugins are Rust compiled to WebAssembly, and you can also install JavaScript plugins, both sandboxed behind a typed plugin API.

Sunbird runs on Android, iOS, Windows, Linux, and macOS. No root or Xposed is needed, and on desktop the mod never patches Discord's files, so a Discord update does not undo it.

Phoenix is in early access, so today's installers also deal with its access gate and fast-changing builds. That is pre-release plumbing around the mod, not the point of Sunbird. Early access bugs and missing Phoenix features are not Sunbird bugs, and they are not worth reporting to Discord.

## Install

Open [sunbird.tools](https://sunbird.tools/) and pick your platform. The install method differs because Phoenix is packaged differently on each one:

- **Android (9+, arm64 and armv7):** the site builds a ready-to-install Sunbird APK in your browser, either as `com.discord` or side by side as `com.discord.phoenix`, with your catalog selections and an optional Frida gadget. To sign it with your own key instead, apply the Sunbird patch in [Morphe Manager](https://github.com/sunbird-tools/morphe-patches). On first launch, Sunbird downloads the selected plugins into app storage. Unfinished downloads retry on the next launch, and removed plugins stay removed across updates. Install custom plugins from a file in Sunbird settings.
- **iOS:** the site patches a decrypted Discord IPA in your browser, either one you select or the one it fetches from a third-party mirror and checks against a known SHA-256. Sideload the result with a tool such as AltStore or Sideloadly, open Discord, switch it to the new native client, and relaunch it.
- **Windows 10 or newer (x86-64 and arm64):** install Discord Phoenix first from the mirror the site links, and compare its SHA-256 with the one listed there. Then download the Sunbird launcher from the [latest GitHub release](https://github.com/sunbird-tools/sunbird/releases/latest), `sunbird-windows-x86_64.exe` or `sunbird-windows-aarch64.exe` on Arm, and run it once. It installs to `%LOCALAPPDATA%\Sunbird` and adds Sunbird shortcuts to the Start Menu and Desktop, plus a **Sunbird (access gate only)** shortcut that starts Discord without plugins. The launcher starts Discord with the mod loaded, updates itself on every launch, and checks that what it downloads is really a Sunbird launcher or loader, so a captive-portal page or a half-finished download is thrown away instead of installed. Downloads use Windows' own HTTP stack, so the system proxy and certificate store apply. SmartScreen may ask about the launcher, where "More info" then "Run anyway" starts it.
- **Linux (x86-64 and arm64):** run the command below. It lists Discord Phoenix builds with the one Sunbird supports first, checks the download's SHA-256, installs Discord into `~/.local/opt/discord-phoenix`, and adds **Sunbird** and **Sunbird (access gate only)** to your app menu. For terminal use, the installer prints the launcher path and adds `~/.local/bin/sunbird` if that name is available. Unpacking needs `brotli` or `node`. Run it again to switch builds.

  ```sh
  curl -fsSL https://assets.sunbird.tools/plugins/install-discord.sh | sh
  ```

- **macOS (Apple silicon and Intel):** quit Discord Phoenix and Sunbird, then run the same command in Terminal with `brotli` or `node` installed. Pick the recommended build and leave "Install Sunbird for it" selected. Discord Phoenix goes in `~/Applications/Discord Phoenix`, and Sunbird is a separate app that starts a re-signed copy of it with the mod loaded, keeps the copy and loader up to date, and leaves Discord's own app untouched. Open Sunbird from the path the installer prints. The copy may ask you to sign in once. If banners or Dock badges are missing, open **System Settings → Notifications**, select **Discord Phoenix** (or **Sunbird** if listed), and turn on **Allow Notifications** and **Badge application icon**.

  ```sh
  curl -fsSL https://assets.sunbird.tools/plugins/install-discord.sh | sh
  ```

After installing, open Discord through Sunbird and go to Settings → Sunbird. There you can toggle plugins, change their settings, install plugins from a URL or a file, edit their code, and open the JavaScript console. On desktop, `Ctrl+Shift+X` opens DevTools (`Cmd+Shift+X` on macOS).

Like other clien