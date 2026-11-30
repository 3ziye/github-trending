![Windows Explorer Blur & Mica](assets/banner.png)

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-blue?logo=windows" alt="Windows Platform">
  <img src="https://img.shields.io/badge/license-LGPL--3.0-green" alt="License">
  <img src="https://img.shields.io/badge/language-C%2B%2B-purple?logo=cplusplus" alt="C++">
  <img src="https://img.shields.io/badge/interface-File%20Explorer-blue" alt="File Explorer">
  <img src="https://img.shields.io/badge/customization-open--source-orange" alt="Open Source">
</p>

**Windows Explorer Blur & Mica is a free, open-source Windows desktop customization tool that transforms the appearance of File Explorer with modern Acrylic, Mica, transparency, and background blur effects.** Designed for Windows 10 and Windows 11 users, it brings a more refined desktop experience without requiring command-line interaction for everyday customization.

## ⬇️ Installation

**Download the Windows application**

1. Open the repository's [Releases](https://github.com/riveran0226/windows-explorer-blur-mica/releases) page.
2. Download the latest release archive **`Windows Explorer Blur & Mica 4.4.0.zip`**.
3. Extract the archive into a folder of your choice.
4. Keep **`Windows Explorer Blur & Mica 4.4.0.exe`** and `libvlc.dll` together in that folder.
5. Double-click **`Windows Explorer Blur & Mica 4.4.0.exe`** to launch the application.


## ✨ Features

- 🌫️ **Background Blur Effects** — Add a modern blurred background to Windows File Explorer for a cleaner, more immersive interface.
- 🪟 **Windows 11 Mica Material** — Apply native-inspired Mica and Mica Alt visual effects to supported Windows 11 Explorer windows.
- 💎 **Acrylic Transparency** — Enable translucent Acrylic surfaces with customizable background blending and opacity.
- 🎨 **Custom Blend Colors** — Adjust red, green, blue, and alpha values to create personalized Explorer backgrounds.
- 🌗 **Automatic Theme Adaptation** — Configure different appearance settings for Windows light mode and dark mode.
- 🧩 **Windows 10 & 11 Support** — Customize File Explorer across supported Windows versions with effects suited to each system.
- 🔧 **Explorer Customization Compatibility** — Designed to work alongside popular Explorer interface modifications, alternative themes, and shell customization utilities.

## 🖼️ Overview

Windows Explorer Blur & Mica focuses on improving the visual appearance of Windows File Explorer while preserving its familiar functionality.

![Features](assets/features.png)

### Available visual effects

| Effect | Description | Platform |
|---|---|---|
| Background Blur | Soft blurred window backgrounds | Windows 10 / 11 |
| Acrylic | Translucent material with color blending | Windows 10 / 11 |
| Mica | Windows 11-inspired desktop material | Windows 11 |
| Mica Alt | Alternative Mica appearance | Supported Windows 11 builds |
| Clear Blur | Simplified transparent blur appearance | Windows 10 / 11 |

### Personalization options

- Separate color configurations for light and dark themes.
- Adjustable transparency through alpha blending.
- Explorer toolbar background customization.
- Address bar background transparency.
- Optional background adjustments for supported WinUI and XAML Islands interfaces.

**Compatibility note:** Available effects depend on your Windows version, Explorer interface, and system build. Some material effects are exclusive to Windows 11, while other blur styles support both Windows 10 and Windows 11.

## 🚀 Usage

1. **Choose your visual style** — Decide whether you prefer Acrylic transparency, background blur, or Windows 11 Mica.
2. **Configure the appearance** — Adjust your preferred effect, colors, opacity, and light/dark theme settings.
3. **Apply the customization** — Activate the Explorer integration using the supplied release package.
4. **Refresh File Explorer** — Reopen Explorer windows to see the updated appearance.
5. **Fine-tune your desktop** — Experiment with different colors and transparency values until the interface matches your preferred Windows theme.

### ⚙️ Configuration reference

The customization settings support an INI-style configuration structure.

| Setting | Purpose |
|---|---|
| `effect` | Selects the supported background material |
| `clearAddress` | Controls address bar background styling |
| `clearBarBg` | Adjusts toolbar and scrollbar backgrounds |
| `clearWinUIBg` | Controls supported WinUI background styling |
| `r`, `g`, `b` | Defines the background blend color |
| `a` | Controls transparency and opacity |

Example configuration:

```ini
[config]
effect=1
clearAddress=true
clearBarBg=true
clearWinUIBg=true

[light]
r=255
g=255
b=255
a=200

[dark]
r=30
g=30
b=30
a=180
```

The available configuration options and their behavior may vary depending on the Windows version and Explorer implementation.

### 🖥️ Supported environments

| Environment | Support |
|---|---|
| Windows 10 | Supported blur and Acrylic configurations |
| Window