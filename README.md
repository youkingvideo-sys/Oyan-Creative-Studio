# Oyan Creative Studio

A desktop workspace for film projects, created by [Azamat Amanbekov](https://www.instagram.com/azugla.metrx). Break down a script, cast a voice, design a set and carry a storyboard into video and VFX.

## Public beta 0.2.0-beta.2

**Using the public beta?** [Support Oyan Creative on Patreon](https://www.patreon.com/OyanCreative) ($15/month) for future app releases, development updates, and filmmaking tutorials. AI provider credits are separate.

> [!WARNING]
> Test release. Windows has no verified publisher signature. The Mac builds are not notarized by Apple. Your system may block installation. Keep security protections on and wait for a signed release if blocked. Back up your projects and close other copies of the studio before upgrading.

| Computer | Recommended download | Alternative |
| --- | --- | --- |
| Windows x64, Intel or AMD | [Windows installer, 238 MB](https://github.com/youkingvideo-sys/Oyan-Creative-Studio/releases/download/v0.2.0-beta.2/Oyan-Creative-Studio-0.2.0-beta.2-win-x64.exe) | |
| Mac with Apple silicon, M series | [Apple silicon disk image, 290 MB](https://github.com/youkingvideo-sys/Oyan-Creative-Studio/releases/download/v0.2.0-beta.2/Oyan-Creative-Studio-0.2.0-beta.2-mac-arm64.dmg) | [Mac ARM64 ZIP](https://github.com/youkingvideo-sys/Oyan-Creative-Studio/releases/download/v0.2.0-beta.2/Oyan-Creative-Studio-0.2.0-beta.2-mac-arm64.zip) |
| Mac with an Intel processor | [Intel disk image, 307 MB](https://github.com/youkingvideo-sys/Oyan-Creative-Studio/releases/download/v0.2.0-beta.2/Oyan-Creative-Studio-0.2.0-beta.2-mac-x64.dmg) | [Mac x64 ZIP](https://github.com/youkingvideo-sys/Oyan-Creative-Studio/releases/download/v0.2.0-beta.2/Oyan-Creative-Studio-0.2.0-beta.2-mac-x64.zip) |

[Release notes](https://github.com/youkingvideo-sys/Oyan-Creative-Studio/releases/tag/v0.2.0-beta.2) · [SHA-256 checksums](https://github.com/youkingvideo-sys/Oyan-Creative-Studio/releases/download/v0.2.0-beta.2/SHA256SUMS.txt)

This public repository distributes installers and instructions only. GitHub's automatic **Source code** archives contain this documentation, not the application.

### Install

- **Windows:** run the downloaded EXE and follow the installer. It bundles the desktop application and its local worker.
- **Mac:** check Apple menu > About This Mac for the chip or processor. Open the matching disk image and drag Oyan Creative Studio into Applications. Use either the DMG or its matching ZIP, not both.
- **Optional file check:** compare the SHA-256 of your installer against the checksum list using `Get-FileHash -Algorithm SHA256 <filename>` in PowerShell or `shasum -a 256 <filename>` on Mac. A matching checksum verifies the download, not the publisher.

### Make your first frame

1. Open **Settings**. Sign into your own fal.ai workspace and [create an API key](https://fal.ai/dashboard/keys) with the [API preset](https://fal.ai/docs/documentation/setting-up/authentication). Paste it into the first fal.ai field and choose **Save and restart**. Never share your key. Additional account permissions are optional; World Labs is separate and subject to provider availability.
2. Use **New Project**. Give it a short name and create one scene in **Script Creator**, or start directly in **Scenes**.
3. Resolve the cast, locations and objects. In **Voice Creator**, connect speakers to voices you have permission to use. Save a mix or select individual lines.
4. In a saved scene, use **Reference assignments** for identity and location, **Action Beat** for movement and dialogue, and **Scene Direction** for the look. Use the slash menu to insert project items.
5. Select **Image**, inspect **JSON**, check the estimate and generate one still. Move to **Video** only once the framing works. Use **VFX** for edits, **Pipeline** for job status and **Gallery** to retrieve the originals.

Projects are local, but online tools send the selected inputs to providers. Internet access, a separate provider account and usage charges may be required. This download contains no credits, private projects or user API keys.
