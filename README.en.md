# Gnome Studio

**[Versión en español](README.md)**

A **local** video production studio for gaming content creators, for Windows 11. Write the script, narrate it with your cloned voice, build a vertical or horizontal video with your animated character, cut clips from your gameplay and prepare your streams with animated frames, screens and alerts. The work happens on your PC. Only what you choose leaves it: the videos you publish with Distribución (Publishing) and whatever you send to a paid AI.

Made by [OcLuckTV](https://github.com/OcLuck). This repository holds the **installers**, the documentation and the screenshots; the source code is private. The app's interface is in Spanish.

![Main dashboard](screenshots/dashboard.png)

## What it does

| Module | What it is for |
|---|---|
| **Projects** | Each video is a project with its scripts, audio and media. |
| **Script editor** | Write or import scripts. An AI assistant can research the topic online and write a draft that you review and approve. |
| **Voice Studio** | Turns the script into narration with your cloned voice (VoiceBox): several takes per sentence, you pick the best and it is assembled for you. |
| **Visual Studio** | Generates backgrounds and scenes with AI on your graphics card (ComfyUI). |
| **Video Studio** | Builds the vertical (9:16) or horizontal (16:9) video scene by scene: your character lip-syncs to the voice, with subtitles and effects. |
| **Gnome Clipper** | Finds the best moments in your OBS recordings (by loudness, by what is said, or by markers you set live with a hotkey) and exports them as vertical or horizontal clips. Your original recording is never modified. |
| **Distribución** (Publishing) | Publishes your videos to TikTok and X through your free Buffer account: per-network text, calendar, manual approval and confirmation with the public link. |
| **Analytics** | YouTube, Twitch and Instagram stats, compared per 1,000 views, plus content ideas. |
| **Stream Studio** | Animated camera frames, lower thirds, full screens ("Starting soon"…) and Twitch alerts, with your character or your images, sounds and your voice. AI pixel art and export to transparent PNG or WebM. Added to OBS with one click. |
| **Connections** | Your API keys, stored encrypted on your PC, each with a step-by-step guide. |

Detailed explanation of each module, with screenshots and what it needs: **[Modules](docs/en/MODULES.md)**.

## Choose what to install

You don't have to use everything. When installing, pick **Completo** (Full), **Streamer** (only Stream Studio and Analytics, much lighter) or the modules you want, and change it later in Settings without losing anything.

![Choosing modules](screenshots/modules.png)

**AI your way:** local (free and private, with Ollama), paid (Claude, ChatGPT or Gemini) or a mix: each assistant role (researcher, writer, creative director, reviewer, illustrator) can use a different AI, and you see roughly what each video costs.

**Game mode:** one button pauses everything that uses the graphics card while you play.

## Screenshots

| | |
|---|---|
| ![First-run setup](screenshots/setup.png) First-run setup | ![Projects](screenshots/projects.png) Projects |
| ![Script editor](screenshots/scripts.png) Script editor with AI | ![Voice Studio](screenshots/voice.png) Voice Studio |
| ![Video Studio](screenshots/video.png) Video Studio | ![Gnome Clipper](screenshots/clipper.png) Gnome Clipper |
| ![Visual Studio](screenshots/visual.png) Visual Studio | ![Analytics](screenshots/analytics.png) Analytics |
| ![Stream Studio](screenshots/stream.png) Stream Studio | ![Twitch alerts](screenshots/stream-alerts.png) Twitch alerts |
| ![Full screen](screenshots/stream-screen.png) "Starting soon" screen | ![Streamer edition](screenshots/modules-streamer-install.png) Streamer edition: only the programs it uses |
| ![Publishing](screenshots/distribution.png) Publishing: preparing a video | ![Queue and calendar](screenshots/distribution-queue.png) Publishing: queue and calendar |
| ![Connections](screenshots/connections.png) Connections | ![Settings](screenshots/settings.png) Settings |

## Download

Get the installer from the [latest release](../../releases/latest):

- `GnomeStudio_x.y.z_x64-setup.exe`: the full edition.
- `GnomeStudio-Streamer_x.y.z_x64-setup.exe`: the streamer edition (only Stream Studio and Analytics). Same program: you can turn on the other modules any time.

- [Installation guide](docs/en/INSTALL.md)
- [User guide](docs/en/USAGE.md)
- [Modules](docs/en/MODULES.md)

## Requirements

- 64-bit Windows 10 or 11.
- Recommended: an NVIDIA graphics card with 8 GB of memory or more (for voice, images and local AI). Without one the app still works, but those parts are slow or unavailable.
- About 2 GB for the app and its basic tools; up to 25 GB if you install every optional tool with its models. The Streamer edition works with just the app and OBS: everything else is optional.

## Updates

The app tells you when a new version is published here. Install it over the old one: your projects and settings are kept.
