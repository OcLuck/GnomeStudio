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
En Configuración repartes los papeles del asistente (investigador, guionista, director creativo, revisor e ilustrador) entre la IA de tu PC y una de pago: Claude, ChatGPT o Gemini. Cada papel puede usar una distinta, y la tarjeta te dice cuánto costará más o menos cada vídeo con los precios actuales, que se actualizan solos al abrir la app.
**Necesita:** Ollama (IA en tu PC) o una clave de Claude, ChatGPT (OpenAI) o Gemini. Sin ellos, el editor funciona igual sin el asistente.

![Editor de guiones](../../screenshots/scripts.png)

### Voice Studio
Convierte el guion en narración con tu voz clonada. Genera varias tomas de cada frase, eliges la mejor de cada una y las une en un solo audio. Con Faster-Whisper comprueba que cada toma dice lo que pone el guion.
**Necesita:** VoiceBox con tu voz creada y FFmpeg. Recomendado: Faster-Whisper.

![Voice Studio](../../screenshots/voice.png)

### Visual Studio
Genera fondos, escenas e ilustraciones con IA en tu gráfica, en el estilo que elijas (por ejemplo, pixel art). Lo que crea va a la Biblioteca para usarlo en tus vídeos. Si pones el papel de ilustrador en una IA de pago (ChatGPT o Gemini), también puedes generar imágenes sin gráfica, con su coste a la vista.
**Necesita:** ComfyUI y una gráfica NVIDIA, o una clave de ChatGPT o Gemini para el ilustrador de pago.

![Visual Studio](../../screenshots/visual.png)

### Video Studio
Monta el vídeo por escenas, en vertical (9:16) u horizontal (16:9): tu personaje mueve la boca con la voz, con subtítulos, fondos, textos y efectos. La vista previa se actualiza al momento y sale un MP4 1080×1920 listo para TikTok, Shorts o Reels, o 1920×1080 para YouTube. Puedes cambiar el formato después sin perder nada.
**Necesita:** FFmpeg, Node.js y el motor de vídeo (Remotion). Tu personaje se importa en la Primera configuración.

![Video Studio](../../screenshots/video.png)

### Gnome Clipper
Busca los mejores momentos de tus grabaciones (gritos, risas, picos de volumen, lo que se dice o las marcas que pones en directo con **Ctrl+Alt+M**) y los exporta con el personaje reaccionando: en vertical, con tu cámara arriba y el juego abajo, o en horizontal, con la grabación entera. Aprende de los clips que exportas o descartas. Tu grabación original nunca se toca.
**Necesita:** FFmpeg. Recomendado: Faster-Whisper y OBS (para las marcas en directo).

![Gnome Clipper](../../screenshots/clipper.png)

### Distribución
Publica tus vídeos en **TikTok** y **X** desde la app. Lo que exportas en Video Studio y Gnome Clipper aparece solo, y también puedes añadir un MP4 de la Biblioteca.

- Eliges las redes una a una, cada una con su título, descripción, hashtags y contador de caracteres.
- Fecha y hora por red, con calendario y cola.
- Antes de publicar comprueba la duración, el tamaño, el formato y el texto, y evita que el mismo vídeo salga dos veces en la misma cuenta.
- De fábrica, nada se publica hasta que pulsas **Aprobar**. Se puede cambiar en general o por proyecto.
- Reintenta los fallos temporales y te avisa si algo necesita tu atención. Solo marca «Publicado» cuando tiene el enlace público.
- No usa IA.

Los vídeos que publicas se suben a Buffer, que los envía a cada red. YouTube e Instagram están pendientes.
**Necesita:** FFmpeg y una cuenta de Buffer (la gratuita admite 3 canales y 10 publicaciones programadas por canal).

![Distribución](../../screenshots/distribution.png)

![Cola y calendario](../../screenshots/distribution-queue.png)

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

| Programa | Proyectos | Guiones | Voice | Visual | Video | Clipper | Distribución | Analytics | Stream |
|---|---|---|---|---|---|---|---|---|---|
| FFmpeg | opcional | | **necesario** | opcional | **necesario** | **necesario** | **necesario** | | opcional |
| Node.js y Remotion | | | | | **necesario** | | | | opcional |
| VoiceBox | | | opcional | | opcional | opcional | | | opcional |
| Faster-Whisper | | | recomendado | | recomendado | recomendado | | | |
| Ollama | opcional | opcional | | | | | | opcional | opcional |
| ComfyUI | | | | opcional | | | | | opcional |
| OBS Studio | | | | | | opcional | | | recomendado |

En el paso **Instalar** de la Primera configuración solo salen los programas de los módulos que elegiste, y cada uno dice qué módulos lo usan.
