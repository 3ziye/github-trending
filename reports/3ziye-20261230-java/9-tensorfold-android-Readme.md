<p align="center">
  <img src="app/src/main/res/drawable/tensorfold_logo.png" alt="TensorFold logo" height="104">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="app/src/main/res/drawable/thinkoff_heart.png" alt="ThinkOff logo" height="104">
</p>

<h1 align="center">LocalFrontier for Android</h1>

<p align="center">
  <strong>Offline voice and text chat on Android. Choose from four AI models, up to Qwen4-35B, all running on the phone</strong><br>
  Powered by TensorFold
</p>

<p align="center">
  <a href="#models">Models</a> ·
  <a href="#measured-numbers">Measured Numbers</a> ·
  <a href="#build-from-source">Build from Source</a> ·
  <a href="#getting-the-model-onto-the-phone">Model</a> ·
  <a href="#licences">Licences</a>
</p>

<p align="center">
  <strong>Three licences:</strong> the app in this repository (UI, voice, build scripts) is <a href="LICENSE">AGPL-3.0</a>.<br>
  The <a href="https://github.com/ThinkOffApp/TensorFold/tree/android-0.8">TensorFold engine</a> that runs the model is Apache 2.0 and lives in its own repository; its NPU kernels are MIT. <a href="#licences">Details</a>
</p>

<p align="center">
  Looking for the iPhone app? See <a href="https://github.com/ThinkOffApp/tensorfold-iphone">ThinkOffApp/tensorfold-iphone</a>.
</p>

---

> [!NOTE]
> **Version 0.8, Remote (free testing version).** Developed and measured on a **Samsung Galaxy Z Fold8**, a **Samsung Galaxy S26 Ultra** and a **RedMagic 12 Pro**.
> The app runs the models on the phone's GPU through Vulkan. Before the first reply it asks the model one question with
> a known answer, and says so if the phone's GPU gets it wrong. Some phones fail that check: Galaxy S26+
> ([#6](https://github.com/ThinkOffApp/tensorfold-android/issues/6)), OnePlus Ace 2 Pro
> ([#5](https://github.com/ThinkOffApp/tensorfold-android/issues/5)) and REDMAGIC NX809J
> ([#3](https://github.com/ThinkOffApp/tensorfold-android/issues/3)). If yours does too, open **Settings > Copy diagnostics**
> and paste the result into an issue. It contains no chat text.

**Get it:** download `LocalFrontier-0.8.apk` from [Releases](https://github.com/ThinkOffApp/tensorfold-android/releases/tag/v0.8), join the Google Play beta at [localfrontier.app](https://localfrontier.app), or [build it yourself](#build-from-source).

**For voice control (Remote):** download `LocalFrontier-0.8-control.apk` from the same page. The Google Play version does not have it.

## Models

Tap the model's name at the top of the chat to choose. Each card shows the size, what the model is good for and whether it
is already on your phone. Switching starts a new chat; your earlier chats stay.

| Model | Download | Good for | Writing speed on a Galaxy S26 Ultra |
| --- | ---: | --- | ---: |
| **LFM3-1.7B** | 3.5 GB | Short questions and quick drafts | 31.8 tok/s |
| **MiniCPM5-2B** | 5.0 GB | Short questions and everyday text | 24.5 tok/s |
| **MiniCPM5-15B-A2.5B** | 10.5 GB | More knowledge than the small ones | 10.1 tok/s |
| **Qwen4-35B-A3B** | about 47 GB | The hardest questions, code, Canvas and tools | 7.8 tok/s, 13.6 at best |

Measured on 17 December 2026 with the 0.6 engine alone, one short answer per model; Qwen4's best run is from 10 December.
A token is a little less than a word. The small models are quick, but they get more facts wrong than Qwen4. Canvas and tools
work with Qwen4 only.

### Quick Start

1. **Check the phone:** 12 GB of RAM or more, Vulkan 1.2, and free storage for the model you choose: about 4 GB for the smallest, 49 GB for Qwen4 (tested on a Galaxy Z Fold8 and a
   Galaxy S26 Ultra).
2. **Install the app** from [Releases](https://github.com/ThinkOffApp/tensorfold-android/releases/tag/v0.8), the Google Play beta (without voice control), or the APK you built. It shows up on the phone as **LocalFrontier** (powered by TensorFold).
3. **Choose a model** in the app and download it (Wi-Fi only by default; it resumes after a pause).
4. **Optional, for Qwen4:** turn on **Fast mode** in Settings. On Snapdragon phones with the newest Hexagon NPU (v81) it reads
   prompts on the NPU; elsewhere it reads them on the GPU.

### New in 0.8

- **Remote: use your phone by voice** (control edition). "Open Instagram", "scroll down", "go back", "show open apps"; open a link or a picture on a page, or say "show more"; "search Chrome for a pizza dough recipe"; brightness, flashlight, do not disturb, timers and alarms; a screenshot in an Instagram story, after you say "do it". Listening stays on in other apps until you stop it, or after ten minutes without a command. **Set up Remote** takes you through each step and tests it.
- **Call by name:** "call Anna". The app asks before it uses your contacts and the phone.
- **Connect and Server mode:** apps can let the model use their own functions, requests wait in line, and Server mode checks the GPU by itself.
- **Speed:** about 16.6 tokens per second with Qwen4 on our RedMagic 12 Pro, the average of four questions in the app. One new method, used on RedMagic, nub