# Installation guide

The app's interface is in Spanish; button names are given in Spanish with their meaning.

## 1. Install Gnome Studio

1. Download the installer from the [latest release](../../../../releases/latest): `GnomeStudio_x.y.z_x64-setup.exe` (full) or `GnomeStudio-Streamer_x.y.z_x64-setup.exe` (only Stream Studio and Analytics). It is the same program; only the starting modules change.
2. Run it. Windows may show "Windows protected your PC" because the installer is not signed: click **More info → Run anyway**.
3. Follow the wizard. It installs for your user only and needs no administrator rights. It adds a desktop and Start menu shortcut.

If WebView2 is missing (older Windows 10), the installer downloads it.

## 2. First-run setup

The first time you open the app, **Primera configuración** (first-run setup) opens with four steps. You can skip it and come back from the menu.

### Step 1 · What will you use

Pick **Completo** (Full), **Streamer** (only Stream Studio and Analytics) or tick the modules you want. Modules you don't pick are hidden from the menu and their programs are not requested in the next step. You can change it later in **Configuración** (Settings) without reinstalling or losing anything. What each module does: [Modules](MODULES.md).

![Choosing modules](../../screenshots/modules.png)

### Step 2 · Install

A list of the programs used by the modules you picked; each says which modules use it. Click **Instalar** (Install) on the missing ones: they are downloaded from their official sites (with winget, the Windows package manager). Accept if Windows asks for permission.

With every module (full edition):

| Program | Needed? | What for |
|---|---|---|
| FFmpeg | **Required** | Cutting, joining and converting video and audio. |
| Node.js | **Required** | Rendering videos. |
| Video engine (Remotion) | **Required** | The pieces that build the character video. Install Node.js first. |
| Faster-Whisper | **Recommended** | Speech to text: automatic subtitles, finding Clipper moments by what is said, and checking the voice matches the script. If you make videos with voice, don't skip it. Installs Python 3.11 if missing and downloads the model (about 5 GB, takes a while). |
| Ollama | Optional | Local AI on your PC (local or mixed mode). |
| OBS Studio | Optional (recommended with Stream Studio) | Recording and streaming; live markers for the Clipper; Stream Studio frames, alerts and screens are added with one click. |
| VoiceBox | Optional (manual) | Voice cloning. Follow the steps shown: download, open, create your voice. |
| ComfyUI | Optional (manual) | AI images. Needs an NVIDIA card. Follow the steps shown. |

In the **Streamer** edition nothing is required: OBS is recommended and everything else is optional (FFmpeg and Remotion to export to video, VoiceBox for lines in your voice in alerts, Ollama and ComfyUI for pixel art). Faster-Whisper is not listed.

![Streamer edition programs](../../screenshots/modules-streamer-install.png)

Anything you don't install shows as **Pendiente** (pending) in its module; everything else keeps working.

### Step 3 · Configure

- **Data folder:** where your projects are stored (default `%LOCALAPPDATA%\GnomeStudio\data`). To use another drive, set `data_dir` in `gnome.config.json` and restart.
- **Your character:** import your character as a `.zip` (a `pack.json` with its images).
- **Example project:** creates a project with a ready-made script to try the whole flow.
- **Connections:** opens the keys screen.

### Step 4 · Resources

- **AI mode:** Local (free, on your PC), Mixed (recommended: Claude researches and writes drafts; the rest on your PC) or Commercial.
- **Local model:** the app recommends one based on your graphics card memory. Click **Descargar y usar** (Download and use); Ollama must be open.

## 3. Connections (optional)

In **Conexiones** (Connections) you paste the keys for the services you want. Each card has **¿Cómo la consigo?** (How do I get it?) with the steps:

- **Claude:** for mixed or commercial AI mode. A key from console.anthropic.com with prepaid credit (cents per script).
- **Tavily:** web search for the local AI. Free up to 1,000 searches a month.
- **YouTube, Twitch, Instagram:** stats in Analytics.
- **Twitch (live alerts):** with your Twitch application's ID and secret saved, go to Stream Studio, card **Twitch en directo** (Twitch live): copy the address shown, add it to your dev.twitch.tv application (OAuth Redirect URL) and click **Iniciar sesión en Twitch** (Sign in to Twitch).
- **Buffer (publish to TikTok and X):** create a free account at buffer.com, connect your networks there and create a key at publish.buffer.com/settings/api with account, posts and assets permissions (`assets:write`). Gnome Studio never asks for your networks' passwords.
- **OBS:** WebSocket password for live markers.

Keys are stored encrypted with Windows data protection: only your Windows user can read them.

## Updating

When a new version is out, the app shows a notice with the link. Download the installer and run it over the old one: your projects, settings and keys are kept.

## Backups

In **Configuración → Copias de seguridad** (Settings → Backups), **Hacer copia ahora** saves a `.zip` with your projects, scripts, settings, encrypted keys and characters (not audio or video). The last 10 are kept.

## Uninstalling

From **Windows Settings → Apps**, or "Uninstall Gnome Studio" in the Start menu. Your data in `%LOCALAPPDATA%\GnomeStudio\data` is not deleted.

## Common problems

- **"VoiceBox / Ollama / ComfyUI no responde" (not responding):** open it and try again.
- **"La gráfica se ha quedado sin memoria" (GPU out of memory):** close the game or other programs using it, or turn on **Modo juego** (game mode).
- **An alert makes no sound in OBS:** in the Browser Source, enable "Control audio via OBS" and raise its volume in the mixer.
- **The window stays on "Arrancando el motor…" (starting the engine):** wait a minute the first time. If it persists, close and reopen the app.
