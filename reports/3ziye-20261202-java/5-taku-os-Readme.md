<h1 align="center">Taku OS</h1>

<p align="center"><img src="docs/media/taku-os-banner.gif" alt="Taku OS — Every era needs its OS, for your phone" width="100%"></p>

<p align="center"><strong>An open-source operating system for your phone, built for the AI era.</strong></p>

<p align="center">AI is part of the system. The agent can work across supported apps, create new ones, use your camera and sensors, and interact with connected devices, subject to device support and permissions.</p>

<p align="center"><a href="#get-started">Get started</a> · <a href="https://docs.taku.ai">Docs</a> · <a href="https://github.com/Taku-OS/taku-os/releases">Releases</a> · <a href="https://taku.ai">Website</a> · <a href="https://discord.gg/NYK47Ngucm">Discord</a> · <a href="LICENSE">License</a></p>

<p align="center">English | <a href="README.zh-CN.md">简体中文</a> | <a href="README.ja.md">日本語</a></p>

## Research Preview

Taku OS is currently in an early stage of development and is intended for testing and development. Preview images are `userdebug` builds signed with public AOSP development keys (`test-keys`) for unlocked bootloaders — **do not re-lock the bootloader (`fastboot flashing lock`)**, do not sideload untrusted APKs, and do not use Taku OS on a primary work or banking phone.

## What is Taku OS?

Taku OS is built on Android and supports common Android apps. You can power the agent with your own API key (BYOK) or sign in with your ChatGPT subscription.

Most phone assistants live inside a single app and wait for a question. In Taku OS, the agent runs on your phone and can use system capabilities directly, allowing tasks to span supported apps, your camera, and system settings. You can explore the system code, understand how it works, and change it to suit your needs.

This repository contains the Taku OS system ROM and documentation, but not the server-side services. Taku for Mac and Marketplace are separate products and are not open source.

## Yours to shape, everywhere

Say what you need. Keep what works. Click any video to watch it in full.

### A home screen made for you

Say “I need a change of mood”, and Taku repaints your wallpaper and builds matching widgets that actually work. Refine it through conversation, save it, and come back to it later.

https://github.com/user-attachments/assets/17dd630e-1bea-4340-9280-8a2630877ad0

<p align="right"><sub>Web demo · sample data</sub></p>

### A Feed you shape

Ask for a plant diary, and Taku puts a watering card with reminders at the top of your Feed.

https://github.com/user-attachments/assets/bec68954-5b38-4f4f-813b-d6c0a3f7e257

<p align="right"><sub>Web demo · sample data</sub></p>

Say “Less Instagram, more about my Kyoto trip”, and Taku turns Instagram down and puts a trip countdown in its place.

https://github.com/user-attachments/assets/f94146e8-47ea-4c48-89a7-1bcca74d9b9a

<p align="right"><sub>Web demo · sample data</sub></p>

### Can't find the app you need? Build one.

Photograph a menu and ask for an app. The agent writes the code, compiles it, installs it, and opens an ordering app with dish photos, nutrition estimates, and a meal log.

https://github.com/user-attachments/assets/5259f48b-9422-4ec7-885e-80bacade1df6

<p align="right"><sub>Pixel 9 · real device · camera and menu kit in review: <a href="https://github.com/Taku-OS/taku-os/pull/58">#58</a></sub></p>

### Settings, without the search

No more digging through menus. Ask the agent to change supported system settings for you.

## Eyes and ears

With Taku OS, the agent can use your phone's hardware to interact with the world around you.

- **Describe a look, get a camera filter.** Tell the agent the look you want, and it adjusts the camera filter while you shoot.
- **Translate a conversation live.** In Tokyo, hear the other person's Japanese translated into English through your earbuds. Reply in English, and the Japanese translation plays through your phone's speaker.
- **Access your phone's hardware.** The camera, microphone, Wi-Fi, Bluetooth, and motion sensors are accessible to the agent through supported interfaces. Availability depends on the device, drivers, and permissions.

## Intelligence everywhere

The agent isn't stuck inside one app. It works across your apps, gets things ready before you ask, and is always within reach.

### Across apps

Ask for a table for four, and Taku reads the group chat in WhatsApp, finds a place in Google Maps and TableCheck that suits everyone, and books it once you pick.

https://github.com/user-attachments/assets/b3a4a4d5-6325-4d3f-8904-c79df1dbfa70

<p align="right"><sub>Web demo · sample data</sub></p>

On a real phone, the agent does this on a background screen while you keep using yours. It runs a poll in the group, books the table, adds it to your calendar, and prepares a ride.

https://github.com/user-attachments/assets/2917a0b2-f791-42c5-bc9c-efa541d0e5e1

<p align="right"><sub>Pixel 9 · real device</sub></p>

### Ready before you ask

Screenshot a 