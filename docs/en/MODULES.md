# Gnome Studio modules

The app's interface is in Spanish; module and button names are given as they appear in the app.

Gnome Studio is made of modules. Use them all or pick only the ones you need: when installing (step 1 of **Primera configuración**, "¿Qué vas a usar?" — what will you use?) or any time in **Configuración** (Settings). Modules you don't pick are hidden from the menu and their programs are not requested. You can turn them on later without reinstalling and without losing anything.

![Choosing modules](../../screenshots/modules.png)

## Two editions

| Edition | What it includes | For whom |
|---|---|---|
| **Completo** (Full) | Every module. | Creators who write, narrate and edit videos, cut clips and also stream. |
| **Streamer** | Only **Stream Studio** and **Analytics**. | Streamers who only want to prepare their streams and see their stats. Much lighter install: no program is required. |

Both are the same program. There are two installers (`GnomeStudio_…` and `GnomeStudio-Streamer_…`) that only change which modules are on the first time it starts. If you have the Streamer edition and want more modules, tick them in **Configuración**.

Always available: **Dashboard** (overview and system status), **Biblioteca** (Library, your files), **Primera configuración** (first-run setup), **Conexiones** (Connections, your keys, encrypted) and **Configuración** (Settings).

## Each module

### Proyectos (Projects)
Each video is a project holding its scripts, audio, images and videos, so nothing gets mixed up.
**Needs:** nothing.

![Projects](../../screenshots/projects.png)

### Editor de guiones (Script editor)
Write or import the text to narrate. An AI assistant can research the topic online and write a draft that you review and approve before narrating. It also reviews scripts (hook, length, titles) and suggests ideas from your stats.
In Settings you split the assistant's roles (researcher, writer, creative director, reviewer and illustrator) between the AI on your PC and a paid one: Claude, ChatGPT or Gemini. Each role can use a different one, and the card shows roughly what each video will cost at current prices, which update on their own when the app opens.
**Needs:** Ollama (AI on your PC) or a Claude, ChatGPT (OpenAI) or Gemini key. Without them the editor works, without the assistant.

![Script editor](../../screenshots/scripts.png)

### Voice Studio
Turns the script into narration with your cloned voice. It makes several takes per sentence, you pick the best one of each and they are joined into one audio file. With Faster-Whisper it checks each take says what the script says.
**Needs:** VoiceBox with your voice created, and FFmpeg. Recommended: Faster-Whisper.

![Voice Studio](../../screenshots/voice.png)

### Visual Studio
Generates backgrounds, scenes and illustrations with AI on your graphics card, in the style you choose (pixel art, for example). Results go to the Library for your videos. If you give the illustrator role to a paid AI (ChatGPT or Gemini), you can also generate images without a graphics card, with the cost shown.
**Needs:** ComfyUI and an NVIDIA graphics card, or a ChatGPT or Gemini key for the paid illustrator.

![Visual Studio](../../screenshots/visual.png)

### Video Studio
Builds the video scene by scene, vertical (9:16) or horizontal (16:9): your character lip-syncs to the voice, with subtitles, backgrounds, text and effects. The preview updates instantly and you get a 1080×1920 MP4 for TikTok, Shorts or Reels, or 1920×1080 for YouTube. You can change the format later without losing anything.
**Needs:** FFmpeg, Node.js and the video engine (Remotion). Your character is imported in the first-run setup.

![Video Studio](../../screenshots/video.png)

### Gnome Clipper
Finds the best moments in your recordings (shouts, laughs, volume peaks, what is said, or markers you set live with **Ctrl+Alt+M**) and exports them with the character reacting: vertical, with your camera on top and the game below, or horizontal, with the whole recording. It learns from the clips you export or discard. Your original recording is never modified.
**Needs:** FFmpeg. Recommended: Faster-Whisper and OBS (for live markers).

![Gnome Clipper](../../screenshots/clipper.png)

### Distribución (Publishing)
Publishes your videos to **TikTok** and **X** from the app. Whatever you export in Video Studio and Gnome Clipper shows up on its own, and you can also add an MP4 from the Library.

- Pick networks one by one, each with its own title, description, hashtags and character counter.
- Date and time per network, with a calendar and a queue.
- Before publishing it checks length, size, format and text, and stops the same video from going out twice on the same account.
- By default nothing is published until you click **Aprobar** (Approve). You can change that globally or per project.
- It retries temporary failures and tells you when something needs your attention. A post is only marked "Publicado" (Published) once it has its public link.
- It doesn't use AI.

The videos you publish are uploaded to Buffer, which sends them to each network. YouTube and Instagram are pending.
**Needs:** FFmpeg and a Buffer account (the free one allows 3 channels and 10 scheduled posts per channel).

![Publishing](../../screenshots/distribution.png)

![Queue and calendar](../../screenshots/distribution-queue.png)

### Analytics
YouTube, Twitch and Instagram stats (or a CSV, e.g. from TikTok or Metricool) in one place, compared per 1,000 views for fair comparisons. With AI, it suggests ideas based on what works best for you.
**Needs:** each network's keys in Connections, or a CSV. Optional: Ollama for ideas.

![Analytics](../../screenshots/analytics.png)

### Stream Studio
Everything shown on your streams, animated and made your way, no design skills needed:

- **Camera frames** with animated borders (rotating gradient, RGB, gold with a shine, frost…), glow, corners and a label.
- **Lower thirds** with your name, your socials or anything you like.
- **Full screens**: "Starting soon" (with a countdown), "Be right back" and "Stream ending", with an animated background and sparks.
- **Live Twitch alerts**: follows, subs, gifts, bits and raids. Each alert with its own text, image, sound and, if you want, a line in your own voice. The figure can be your character, any image of yours, or nothing.
- **AI pixel art** for icons, buttons, decorations and characters, from a description and, optionally, a reference image.
- **Export** any asset to PNG or to a WebM video with a transparent background.

They are added to OBS with one click and update instantly when you change them in the app, without touching OBS.
**Needs:** nothing required. Recommended: OBS Studio. Optional: Twitch connection (alerts), VoiceBox (lines in your voice), ComfyUI and Ollama (pixel art), FFmpeg and the video engine (export).

![Stream Studio](../../screenshots/stream.png)

| | |
|---|---|
| ![Alerts](../../screenshots/stream-alerts.png) Twitch alerts | ![Full screen](../../screenshots/stream-screen.png) "Starting soon" screen |

### Skills
Saved instructions for the AI assistant (for example, how your channel's videos are narrated or edited), so it always works the same way.
**Needs:** nothing.

## Which program each module uses

| Program | Projects | Scripts | Voice | Visual | Video | Clipper | Publishing | Analytics | Stream |
|---|---|---|---|---|---|---|---|---|---|
| FFmpeg | optional | | **required** | optional | **required** | **required** | **required** | | optional |
| Node.js and Remotion | | | | | **required** | | | | optional |
| VoiceBox | | | optional | | optional | optional | | | optional |
| Faster-Whisper | | | recommended | | recommended | recommended | | | |
| Ollama | optional | optional | | | | | | optional | optional |
| ComfyUI | | | | optional | | | | | optional |
| OBS Studio | | | | | | optional | | | recommended |

The **Instalar** (Install) step of the first-run setup only lists the programs of the modules you picked, and each one says which modules use it.
