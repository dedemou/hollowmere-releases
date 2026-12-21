# Hollowmere: tester downloads

Alpha testing my game. **Current build: 0.62** (2026-12-21)

## Download
- **[Hollowmere-Setup.exe](https://github.com/dedemou/hollowmere-releases/raw/main/Hollowmere-Setup.exe)** (79 MB): the installer. Start here.
- [Hollowmere-Windows.zip](https://github.com/dedemou/hollowmere-releases/raw/main/Hollowmere-Windows.zip) (91 MB): the same game without an installer.

Tester build of **Hollowmere**, a cozy village where every villager remembers what you say and do. Their talk comes from a small language model that runs on your own computer, and nothing you type is sent anywhere.

## Install
1. Download **Hollowmere-Setup.exe** below and run it. It needs no admin rights and adds a desktop shortcut.
   - If Windows shows "Windows protected your PC", click **More info** and then **Run anyway**. The installer isn't signed.
   - Prefer not to install? Download **Hollowmere-Windows.zip** instead, unzip it and run `Hollowmere.exe`.
2. On first start the game asks to download the villagers' model: about **4.3 GB, once**, with a progress bar. If it gets interrupted, it carries on next time.

## What you need
- Windows 10 or 11, 64-bit, and about 6 GB of free disk space.
- Best: a graphics card with 6 GB or more of video memory (NVIDIA, AMD or Intel). Replies then take about a second.
- Without one, it runs on the processor. That's slower (5 to 20 s a reply); 16 GB of RAM is recommended.

## Reporting problems
- F2 flags a moment in the session record, kept in `%APPDATA%\Godot\app_userdata\Hollowmere\logs`.
- If the villagers never wake up, send `chat.log` and `embed.log` from the `llm` folder where the game is installed.

Uninstall from the Start menu (Hollowmere > Uninstall) or from Windows Settings > Apps.

Licences: llama.cpp (MIT), Google Gemma 4 E4B (Apache 2.0, quantised by Unsloth), nomic-embed-text v1.5 (Apache 2.0). The model files are downloaded from their own sources.

SHA-256
- Hollowmere-Setup.exe `0215645d6ae6f6be31579e45c037c9aa3c0ea35bf61e11d1cb962f2fa46c2d43`
- Hollowmere-Windows.zip `c0eeaaf5445b328c6390560fb4f9a3833104f3c35e2605b1ac66563432c0a084`
