# WSA-Next

<div align="center">

[![WSA-Next: Android 15 on Windows 11 (Full Install, Google Play, ARM64 & Uninstall Demo)](https://img.youtube.com/vi/DkJuwOoKdv4/maxresdefault.jpg)](https://www.youtube.com/watch?v=DkJuwOoKdv4)

*▶ Click above to watch the full install, Google Play, ARM64 and uninstall demo on YouTube (3 min 20 s, 1080p)*

<br><br>

![WSA-Next](images/wsa.webp)

</div>

Android 15 for the **Windows Subsystem for Android 2407** host, built from AOSP source
(`android-15.0.0_r36`, build `BP1A.250505.005.D1`).

Microsoft ended WSA with Android 13 (`2407.40000.4.0`). The Windows side of WSA
(`WsaClient`, `WsaService`, the Hyper-V VM and the vendor partition with the
Windows HALs) still works on current Windows 11, so the Android side can move on by
itself. WSA-Next replaces the Android **system**, **system_ext**, **product** images
and the **Linux 6.18.64.1 LTS kernel** (built from Microsoft's `linux-msft-wsl-6.18.y`
baseline with Android 15 ACK ports), while keeping Microsoft's Windows host and vendor partition.

**Download:** `WSA-Next.msi` (installer) or `WSA-Next.zip` (portable) from the [latest release](https://github.com/wesmar/wsa-next/releases/latest).

## Quick start

New to WSA? These are the steps and the commands, as they are typed. Run `WSA-Next.msi` (or
unpack `WSA-Next.zip`); it installs `WSA-Next.exe` and its 20 language files into
`C:\Program Files\WSA-Next`, and `WSA-Next.exe` fetches the Android 15 images on its own.

It needs 64-bit Windows 11, version 21H2 or newer: 26H2 is the current release it is tested on,
and current Windows Insider builds work as well. Still on Windows 10 (version 2004 or newer)? A
separate, legacy build installs the same Android release:
[WSA-Next for Windows 10](https://github.com/wesmar/wsa-next/releases/tag/windows10).
Windows on ARM (Snapdragon X)? Get `WSA-Next-arm64.msi` from the experimental
[ARM64 preview](https://github.com/wesmar/wsa-next/releases/tag/arm64-preview). Android starts
and runs 64-bit apps on Snapdragon X. Apps with native code need an `arm64-v8a` build.
Share test results in [Discussion #24](https://github.com/wesmar/wsa-next/discussions/24).

**1. Install.** Run `WSA-Next.msi`, then press **Install** in WSA-Next. Windows asks for administrator rights;
WSA-Next may ask to turn on developer mode and the Virtual Machine Platform (then Windows
restarts once). When it is done, Android apps open as normal Windows windows.

**The first start takes a few minutes - that is normal.** Android sets itself up the way a new
phone does: it prepares every preinstalled app and its user data, so the fans may spin for a
while. In the WSA settings, **Apps** shows "0 apps found" until Android has started, and the
apps then appear one by one (YouTube, the largest, comes last) - in the list and in the Start
menu. Later starts take seconds.

**Register the PC with Google once.** For Google, a new WSA-Next installation is a new device
that is not certified, and Google Play works fully only after the device is registered. WSA-Next
makes that a 30-second job: as soon as Play services have the device's ID, WSA-Next shows the
Windows notification **"Register this PC with Google Play"**. Click it: the ID goes to the
Windows clipboard and <https://www.google.com/android/uncertified> opens in your Windows
browser. Sign in with your Google account, paste the ID, press **Register**. The notification
comes back after every start until you have clicked it. The same is always at hand: the
**Register…** button in the window's **This PC** card (row **Google Play**), **Android › Register
with Google Play…**, the menu of WSA-Next's notification-area icon, or
`WSA-Next.exe register`. When Android has not handed the ID over yet, WSA-Next starts it and
opens the page as soon as the ID arrives.

```mermaid
%%{init: {"flowchart": {"curve": "basis"}} }%%
flowchart LR
    classDef droid fill:#052e1a,stroke:#3ddc84,stroke-width:2px,color:#ecfdf5
    classDef win fill:#0f172a,stroke:#38bdf8,stroke-width:1.5px,color:#f0f9ff
    classDef you fill:#2e1065,stroke:#a78bfa,stroke-width:2px,color:#ffffff

    PS(["Play services<br/>check in with Google"]):::droid --> ID(["WSA-Next reads<br/>the device ID"]):::droid
    ID -->|"vsock"| N(["Windows notification<br/>Register this PC with Google Play"]):::win
    N -->|"click"| C(["ID in the clipboard<br/>Google's page in your browser"]):::win
    C --> R(["Sign in · paste · Register"]):::you
```

A few minutes later, open the Play Store and sign in (or create an account). Chrome, WebView
and the Play Store then update themselves to the current versions. Google may e-mail a
security alert about a sign-in on a new Android device, and a sign-in before the registration
may be refused as a possible risk: both are Google's usual reaction to a new device - register
first, then sign in again.

A new installation is a new device for Google; an update of WSA-Next keeps the registration.
The same registration fixes the Play Store screen "Updatin