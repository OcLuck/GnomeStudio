# Los módulos de Gnome Studio

Gnome Studio está hecho de módulos. Puedes usarlos todos o elegir solo los que necesitas: al instalar (paso 1 de la **Primera configuración**, «¿Qué vas a usar?») o cuando quieras en **Configuración**. Lo que no eliges no sale en el menú y sus programas no se piden. Puedes activarlo más tarde sin reinstalar y sin perder nada.

![Elegir los módulos](../../screenshots/modules.png)

## Dos versiones

| Versión | Qué trae | Para quién |
|---|---|---|
| **Completo** | Todos los módulos. | Quien escribe, narra y monta vídeos, saca clips y además hace directos. |
| **Streamer** | Solo **Stream Studio** y **Analytics**. | Quien solo quiere preparar sus directos y ver sus estadísticas. Se instala mucho más ligera: no hace falta ningún programa obligatorio. |

Las dos son el mismo programa. Hay dos instaladores (`GnomeStudio_…` y `GnomeStudio-Streamer_…`) que solo cambian los módulos con los que arranca la primera vez. Si tienes la versión Streamer y quieres más módulos, márcalos en **Configuración**.

Siempre están: **Dashboard** (resumen y estado del sistema), **Biblioteca** (tus archivos), **Primera configuración**, **Conexiones** (tus claves, cifradas) y **Configuración**.

## Cada módulo

### Proyectos
Cada vídeo es un proyecto: dentro quedan sus guiones, sus audios, sus imágenes y sus vídeos. Así no se mezcla nada.
**Necesita:** nada.

![Proyectos](../../screenshots/projects.png)

### Editor de guiones
Escribes o importas el texto que se va a narrar. Un asistente de IA puede investigar el tema en internet y escribir un borrador; tú lo revisas y lo apruebas antes de narrarlo. También revisa guiones (gancho, duración, títulos) y propone ideas a partir de tus estadísticas.
**Necesita:** Ollama (IA en tu PC) o una clave de Claude (modo mixto o comercial). Sin ellos, el editor funciona igual sin el asistente.

![Editor de guiones](../../screenshots/scripts.png)

### Voice Studio
Convierte el guion en narración con tu voz clonada. Genera varias tomas de cada frase, eliges la mejor de cada una y las une en un solo audio. Con Faster-Whisper comprueba que cada toma dice lo que pone el guion.
**Necesita:** VoiceBox con tu voz creada y FFmpeg. Recomendado: Faster-Whisper.

![Voice Studio](../../screenshots/voice.png)

### Visual Studio
Genera fondos, escenas e ilustraciones con IA en tu gráfica, en el estilo que elijas (por ejemplo, pixel art). Lo que crea va a la Biblioteca para usarlo en tus vídeos.
**Necesita:** ComfyUI y una gráfica NVIDIA.

![Visual Studio](../../screenshots/visual.png)

### Video Studio
Monta el vídeo vertical (9:16) por escenas: tu personaje mueve la boca con la voz, con subtítulos, fondos, textos y efectos. La vista previa se actualiza al momento y sale un MP4 1080×1920 listo para TikTok, Shorts o Reels.
**Necesita:** FFmpeg, Node.js y el motor de vídeo (Remotion). Tu personaje se importa en la Primera configuración.

![Video Studio](../../screenshots/video.png)

### Gnome Clipper
Busca los mejores momentos de tus grabaciones (gritos, risas, picos de volumen, lo que se dice o las marcas que pones en directo con **Ctrl+Alt+M**) y los exporta en vertical con tu cámara y el personaje reaccionando. Aprende de los clips que exportas o descartas. Tu grabación original nunca se toca.
**Necesita:** FFmpeg. Recomendado: Faster-Whisper y OBS (para las marcas en directo).

![Gnome Clipper](../../screenshots/clipper.png)

### Analytics
Las estadísticas de YouTube, Twitch e Instagram (o de un CSV, por ejemplo de TikTok o Metricool) en un solo sitio, comparadas por cada 1.000 vistas para que la comparación sea justa. Con IA, te propone ideas según lo que mejor te funciona.
**Necesita:** las claves de cada red en Conexiones, o un CSV. Opcional: Ollama para las ideas.

![Analytics](../../screenshots/analytics.png)

### Stream Studio
Todo lo que se ve en tus directos, animado y hecho a tu gusto, sin saber diseño:

- **Marcos de cámara** con bordes animados (gradiente que gira, RGB, oro con destello, escarcha…), brillo, esquinas y etiqueta.
- **Barras inferiores** con tu nombre, tus redes o lo que quieras.
- **Pantallas completas**: «Empezamos pronto» (con cuenta atrás), «Vuelvo enseguida» y «Fin del directo», con fondo animado y chispas.
- **Alertas de Twitch** en directo: seguidores, suscripciones, regalos, bits y raids. Cada alerta con su texto, su imagen, su sonido y, si quieres, una frase con tu voz. La figura puede ser tu personaje, cualquier imagen tuya o nada.
- **Pixel art con IA** para iconos, botones, adornos y personajes, a partir de una descripción y, si quieres, de una imagen de referencia.
- **Exportar** cualquier recurso a PNG o a vídeo WebM con fondo transparente.

Se añaden a OBS con un botón y cambian al momento cuando los tocas en la app, sin tocar OBS.
**Necesita:** nada obligatorio. Recomendado: OBS Studio. Opcional: conexión con Twitch (alertas), VoiceBox (frases con tu voz), ComfyUI y Ollama (pixel art), FFmpeg y el motor de vídeo (exportar).

![Stream Studio](../../screenshots/stream.png)

| | |
|---|---|
| ![Alertas](../../screenshots/stream-alerts.png) Alertas de Twitch | ![Pantalla completa](../../screenshots/stream-screen.png) Pantalla «Empezamos pronto» |

### Skills
Instrucciones guardadas para el asistente de IA (por ejemplo, cómo se narran o se montan los vídeos de tu canal), para que trabaje siempre igual.
**Necesita:** nada.

## Qué programa usa cada módulo

| Programa | Proyectos | Guiones | Voice | Visual | Video | Clipper | Analytics | Stream |
|---|---|---|---|---|---|---|---|---|
| FFmpeg | opcional | | **necesario** | opcional | **necesario** | **necesario** | | opcional |
| Node.js y Remotion | | | | | **necesario** | | | opcional |
| VoiceBox | | | opcional | | opcional | opcional | | opcional |
| Faster-Whisper | | | recomendado | | recomendado | recomendado | | |
| Ollama | opcional | opcional | | | | | opcional | opcional |
| ComfyUI | | | | opcional | | | | opcional |
| OBS Studio | | | | | | opcional | | recomendado |

En el paso **Instalar** de la Primera configuración solo salen los programas de los módulos que elegiste, y cada uno dice qué módulos lo usan.
