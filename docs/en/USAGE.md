# User guide

The app's interface is in Spanish; button names are given in Spanish with their meaning.

The typical path of a video: **idea → script → voice → video**. Separately, **clips** from your gameplay and your **stream assets**. If you only use some modules (the Streamer edition, for example), jump to their section.

The **?** buttons in the app explain the less obvious parts when you hover over them.

## 1. Create a project

In **Proyectos** (Projects), type the video's name and click **Crear proyecto** (Create project). Everything for that video (scripts, voices, images, videos) lives inside it.

## 2. Write the script

In **Editor de guiones** (Script editor), with the project selected:

- **+ Nuevo guion** (New script) to write it yourself, or **Importar** (Import) a `.txt` / `.md` file (the original is not modified).
- **Guion con IA** (AI script): type the topic ("guide to making gold fast"), pick **Corto** (short, 60-90 s) or **Largo** (long, 4-7 min) and click **Escribir borrador** (Write draft). With "Buscar en internet" (search the web) ticked, the AI reads sources and, in mixed mode, marks each fact as confirmed, single-source or contradictory.
- The draft arrives as **Borrador IA** (AI draft): review it, fix it and click **Aprobar guion** (Approve script). Until then it cannot be narrated.

## 3. Narrate with your voice

In **Voice Studio** (VoiceBox must be open with your voice created):

1. Create a **perfil de voz** (voice profile) from your VoiceBox voice (first time only).
2. Pick the project and script and create a narration: the script is split into sentences and several takes are generated for each.
3. Listen and pick the best take for each sentence. With Faster-Whisper installed, the app checks that each take says what the script says.
4. **Montar narración** (Assemble narration): the chosen takes are joined into one audio file.

## 4. Build the video

In **Video Studio**:

1. Pick the project, name the video and choose the **narración montada** (assembled narration). Scenes are created from its sentences.
2. Adjust each scene: character pose and animation, background (image or video from the Library or Visual Studio), texts and effects. The preview updates instantly.
3. Click **Renderizar MP4** (Render MP4): you get a 1080×1920 vertical video, ready for TikTok, Shorts or Reels, with subtitles.

## 5. AI images (optional)

In **Visual Studio** (needs ComfyUI) you describe a scene and it generates backgrounds or illustrations on your graphics card. Results go to the Library for use in your videos.

## 6. Clips from your gameplay

In **Gnome Clipper**:

1. Pick a recording from the Library or paste the path of a video (OBS, a downloaded YouTube video…).
2. Choose the **pista de audio** (audio track; in OBS, track 1 is usually the full mix) and click **Buscar momentos** (Find moments). It finds shouts, laughs and volume peaks; with Faster-Whisper, also what is said.
3. Review the moments, adjust start and end and export: you get a vertical clip with your camera and the character reacting. The original recording is never modified.
4. **Live:** with OBS connected, press **Ctrl+Alt+M** during play when something happens. A sound confirms it and that second is marked as a moment.

Every clip you export or discard teaches the Clipper which kind of moments you like.

## 7. Publish your videos

First connect Buffer (see the [installation guide](INSTALL.md)). In **Distribución** (Publishing):

1. In **Bandeja** (Tray), pick an exported video or add an MP4 from the Library.
2. Tick the networks, write each one's title, description and hashtags, and choose **Cuanto antes** (as soon as possible) or a day and time.
3. Click **Añadir a la cola** (Add to queue). If the video or the text breaks a network's limits, it tells you what is wrong.
4. In **Cola y calendario** (Queue and calendar), click **Aprobar** (Approve). Once the network returns the link it becomes "Publicado" (Published).

Posts marked "Programado" (Scheduled) are published by Buffer even if your PC is off. Those still "En cola" (Queued) need Gnome Studio open.

![Queue and calendar](../../screenshots/distribution-queue.png)

## 8. Analyze your channels

In **Analytics**, connect YouTube, Twitch or Instagram (with the keys from Connections) or import a CSV. You see each post's metrics per 1,000 views, for fair comparisons, plus content ideas based on what works best.

## 9. Prepare your streams

In **Stream Studio**:

1. In **Nuevo recurso** (New asset), choose what to create (camera frame, lower third, full screen or Twitch alerts), name it, pick a starting style (Arcano, RGB gamer, Oro del tesoro, Escarcha…) and click **Crear** (Create).
2. Adjust it with the controls: colours, speed, glow, font, text… The **vista previa** (preview) moves exactly as it will on stream.
3. Click **Añadir a OBS** (Add to OBS; OBS open with its WebSocket enabled) and it appears as a Browser Source. Change anything in the app and it changes in OBS instantly.
4. **Alerts:** connect Twitch (see the installation guide) and test each alert with its button. Each type has its own text (`{nombre}` = name, `{cantidad}` = amount), image, sound and, with VoiceBox, a line in your voice. The figure can be your character, an image of yours or nothing.
5. **Pixel art:** describe what you want (an icon, a button, a decoration or a character) and the AI makes 4 versions with a transparent background. You can upload a reference image and choose how closely to follow it.
6. **Export:** any asset can be saved as PNG or as a WebM video with a transparent background, for use in other programs.

![Stream Studio](../../screenshots/stream.png)

## While you play

Turn on **Modo juego** (game mode, bottom left): it pauses everything that uses the graphics card so your game runs smoothly. When you turn it off, tasks resume where they were. Gnome Studio never runs more than one heavy GPU task at a time.

## Your files

- Everything Gnome Studio creates goes to the data folder (**Configuración → Carpeta de datos**).
- It never modifies your original files: it imports them or creates new copies.
- Make backups from **Configuración → Copias de seguridad** (Settings → Backups).
