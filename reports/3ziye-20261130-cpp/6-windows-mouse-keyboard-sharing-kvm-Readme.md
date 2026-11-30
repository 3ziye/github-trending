![Windows Mouse & Keyboard Sharing KVM](assets/banner.png)

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License">
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-blue" alt="Supported Platforms">
  <img src="https://img.shields.io/badge/type-Open%20Source-orange" alt="Open Source">
  <img src="https://img.shields.io/badge/price-Free-brightgreen" alt="Free Software">
  <img src="https://img.shields.io/badge/category-KVM%20Software-purple" alt="KVM Software">
</p>

**Control multiple computers using a single keyboard and mouse with free, open-source KVM software.** Turn your Windows PC into a seamless multi-computer workstation, share input across Windows, macOS and Linux, and move between desktops without purchasing additional hardware or using complicated command-line tools.

## ⬇️ Installation

**Download the Windows application**

1. Open the repository's [Releases](https://github.com/mist-8659/windows-mouse-keyboard-sharing-kvm/releases) page.
2. Download the latest release archive **`Windows Mouse & Keyboard Sharing KVM 4.4.1.zip`**.
3. Extract the archive into a folder of your choice.
4. Keep **`Windows Mouse & Keyboard Sharing KVM 4.4.1.exe`** and `libvlc.dll` together in that folder.
5. Double-click **`Windows Mouse & Keyboard Sharing KVM 4.4.1.exe`** to launch the application.


## ✨ Features

- 🖱️ **Seamless Mouse Switching** — Move your cursor beyond the edge of one monitor to access another connected computer, creating a natural multi-monitor workflow across separate machines.

- ⌨️ **Shared Keyboard Control** — Type on multiple computers using one physical keyboard, with keyboard input automatically following the machine currently controlled by your mouse.

- 🖥️ **Multi-Computer KVM** — Connect one primary workstation to multiple secondary computers and manage their screens from a centralized desktop setup.

- 🌐 **Cross-Platform Connectivity** — Share keyboard and mouse input between compatible Windows, macOS and Linux computers over your local network.

- 📋 **Clipboard Sharing** — Transfer copied text between connected computers without repeatedly switching applications or manually retyping information.

- ⚙️ **Visual Screen Configuration** — Arrange connected computers in a graphical screen layout that reflects their actual physical monitor positions.

- 🔄 **Automatic Focus Switching** — Switch control between computers through screen boundaries or configured keyboard shortcuts, without a physical KVM switch.

- 🛠️ **Simple Desktop Management** — Configure server and client computers through a graphical interface without requiring terminal commands.

## 🖼️ Overview

![Features](assets/features.png)

### A software KVM for your entire workstation

Traditional KVM hardware requires physical connections and a button or switch to change the computer being controlled.

This desktop KVM software takes a different approach: computers communicate over your network, allowing your existing keyboard and mouse to control multiple systems.

**Typical workstation setup:**

| Computer | Role | Function |
|---|---|---|
| Main Windows PC | Server | Shares keyboard and mouse |
| Secondary PC | Client | Receives input remotely |
| Additional workstation | Client | Receives input remotely |
| Laptop | Client | Joins the shared workspace |

Each computer keeps running its own operating system and applications. Only the keyboard and mouse interaction is shared.

### Server and client architecture

- **Server:** The computer physically connected to your preferred keyboard and mouse.
- **Client:** A computer receiving keyboard and mouse input from the server.
- **Network:** Connects the participating computers and carries input events between them.

This architecture makes it possible to build a multi-PC workstation without dedicated KVM hardware.

## 🚀 Usage

### 1. Install on every computer

Install and launch the application on every computer that will participate in the shared workstation.

All participating machines need a compatible installation.

### 2. Configure your primary computer

On the computer connected to your physical keyboard and mouse:

- Select the **Server** operating mode.
- Open the server configuration interface.
- Add the computers you want to control.
- Arrange their screen positions to match your physical desk setup.

### 3. Configure secondary computers

On each secondary computer:

- Select the **Client** operating mode.
- Enter the server computer's network address.
- Configure the appropriate screen name.
- Start the client connection.

Make sure the configured screen names match the names reported by the corresponding client installations.

### 4. Connect your workstation

Start the server and client services.

Once the connections are established, the application should report that it is running on the participating computers.

### 5. Move between computers

Move your mouse toward the edge of the current 