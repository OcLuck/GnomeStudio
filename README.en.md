# Gnome Studio

**[Versión en español](README.md)**

A **local** video production studio for gaming content creators, for Windows 11. Write the script, narrate it with your cloned voice, build a vertical video with your animated character and cut clips from your gameplay. Everything runs on your PC: your videos, your voice and your keys never leave it.

Made by [OcLuckTV](https://github.com/OcLuck). This repository holds the **installers**, the documentation and the screenshots; the source code is private. The app's interface is in Spanish.

![Main dashboard](screenshots/dashboard.png)

## What it does

| Module | What it is for |
|---|---|
| **Projects** | Each video is a project with its scripts, audio and media. |
| **Script editor** | Write or import scripts. An AI assistant can research the topic online and write a draft that you review and approve. |
| **Voice Studio** | Turns the script into narration with your cloned voice (VoiceBox): several takes per sentence, you pick the best and it is assembled for you. |
| **Visual Studio** | Generates backgrounds and scenes with AI on your graphics card (ComfyUI). |
| **Video Studio** | Builds the vertical (9:16) video scene by scene: your character lip-syncs to the voice, with subtitles and effects. |
| **Gnome Clipper** | Finds the best moments in your OBS recordings (by loudness, by what is said, or by markers you set live with a hotkey) and exports them as vertical clips. Your original recording is never modified. |
| **Analytics** | YouTube, Twitch and Instagram stats, compared per 1,000 views, plus content ideas. |
| **Connections** | Your API keys, stored encrypted on your PC, each with a step-by-step guide. |

**AI your way:** local (free and private, with Ollama), mixed (Claude researches and cross-checks sources; everything else on your PC) or commercial.

**Game mode:** one button pauses everything that uses the graphics card while you play.

## Screenshots

| | |
|---|---|
| ![First-run setup](screenshots/setup.png) First-run setup | ![Projects](screenshots/projects.png) Projects |
| ![Script editor](screenshots/scripts.png) Script editor with AI | ![Voice Studio](screenshots/voice.png) Voice Studio |
| ![Video Studio](screenshots/video.png) Video Studio | ![Gnome Clipper](screenshots/clipper.png) Gnome Clipper |
| ![Visual Studio](screenshots/visual.png) Visual Studio | ![Analytics](screenshots/analytics.png) Analytics |
| ![Connections](screenshots/connections.png) Connections | ![Settings](screenshots/settings.png) Settings |

## Download

Get `Gnome Studio_x.y.z_x64-setup.exe` from the [latest release](../../releases/latest).

- [Installation guide](docs/en/INSTALL.md)
- [User guide](docs/en/USAGE.md)

## Requirements

- 64-bit Windows 10 or 11.
- Recommended: an NVIDIA graphics card with 8 GB of memory or more (for voice, images and local AI). Without one the app still works, but those parts are slow or unavailable.
- About 2 GB for the app and its basic tools; up to 25 GB if you install every optional tool with its models.

## Updates

The app tells you when a new version is published here. Install it over the old one: your projects and settings are kept.
