# Guía de uso

El camino típico de un vídeo: **idea → guion → voz → vídeo**. Y aparte, **clips** de tus partidas y los **recursos de tus directos**. Si solo usas algunos módulos (por ejemplo, la versión Streamer), ve directo a su apartado.

Los botones **?** de la app explican al pasar el ratón las partes que no son obvias.

## 1. Crea un proyecto

En **Proyectos**, escribe el nombre del vídeo y pulsa **Crear proyecto**. Todo lo que hagas para ese vídeo (guiones, voces, imágenes, vídeos) queda dentro.

## 2. Escribe el guion

En **Editor de guiones**, con el proyecto elegido:

- **+ Nuevo guion** para escribirlo tú, o **Importar** un `.txt` / `.md` (el original no se modifica).
- **Guion con IA:** escribe el tema («guía para conseguir oro rápido»), elige **Corto** (60-90 s) o **Largo** (4-7 min) y pulsa **Escribir borrador**. Con «Buscar en internet» marcado, la IA lee fuentes y, en modo mixto, marca cada dato como confirmado, de una sola fuente o contradictorio.
- El borrador llega como **Borrador IA**: revísalo, corrígelo y pulsa **Aprobar guion**. Hasta entonces no se puede narrar.

## 3. Narra con tu voz

En **Voice Studio** (necesita VoiceBox abierto con tu voz creada):

1. Crea un **perfil de voz** a partir de tu voz de VoiceBox (solo la primera vez).
2. Elige el proyecto y el guion y crea una narración: el guion se divide en frases y se generan varias tomas de cada una.
3. Escucha y elige la mejor toma de cada frase. Con Faster-Whisper instalado, la app comprueba que cada toma dice lo que pone el guion.
4. **Montar narración**: une las tomas elegidas en un solo audio.

## 4. Monta el vídeo

En **Video Studio**:

1. Elige el proyecto, ponle nombre al vídeo y elige la **narración montada**. Las escenas salen de sus frases.
2. Ajusta cada escena: pose y animación del personaje, fondo (imagen o vídeo de la Biblioteca o de Visual Studio), textos y efectos. La vista previa se actualiza al momento.
3. Pulsa **Renderizar MP4**: sale un vídeo vertical 1080×1920 listo para TikTok, Shorts o Reels, con subtítulos.

## 5. Imágenes con IA (opcional)

En **Visual Studio** (necesita ComfyUI) describes una escena y genera fondos o ilustraciones con tu gráfica. Lo generado va a la Biblioteca para usarlo en tus vídeos.

## 6. Clips de tus partidas

En **Gnome Clipper**:

1. Elige una grabación de la Biblioteca o pega la ruta de un vídeo (OBS, YouTube descargado…).
2. Elige la **pista de audio** (en OBS, la 1 suele ser la mezcla completa) y pulsa **Buscar momentos**. Encuentra gritos, risas y picos de volumen; con Faster-Whisper, también lo que se dice.
3. Revisa los momentos, ajusta inicio y fin y exporta: se crea un clip vertical con tu cámara y el personaje reaccionando. La grabación original nunca se toca.
4. **En directo:** con OBS conectado, pulsa **Ctrl+Alt+M** durante la partida cuando pase algo. Suena un aviso y ese segundo queda marcado como momento.

Cada clip que exportas o descartas enseña al Clipper qué tipo de momentos te gustan.

## 7. Publica tus vídeos

Antes, conecta Buffer (ver la [guía de instalación](INSTALACION.md)). En **Distribución**:

1. En **Bandeja**, elige un vídeo exportado o añade un MP4 de la Biblioteca.
2. Marca las redes, escribe el título, la descripción y los hashtags de cada una, y elige **Cuanto antes** o un día y una hora.
3. Pulsa **Añadir a la cola**. Si el vídeo o el texto no cumplen los límites de la red, te dice qué falla.
4. En **Cola y calendario**, pulsa **Aprobar**. Cuando la red da el enlace, pasa a «Publicado».

Lo «Programado» lo publica Buffer aunque apagues el PC. Lo que sigue «En cola» necesita Gnome Studio abierto.

![Cola y calendario](../../screenshots/distribution-queue.png)

## 8. Analiza tus redes

En **Analytics**, conecta YouTube, Twitch o Instagram (con las claves de Conexiones) o importa un CSV. Verás las métricas de cada publicación por cada 1.000 vistas, para comparar vídeos justos, e ideas de contenido según lo que mejor funciona.

## 9. Prepara tus directos

En **Stream Studio**:

1. En **Nuevo recurso**, elige qué crear (marco de cámara, barra inferior, pantalla completa o alertas de Twitch), ponle nombre, elige un estilo de partida (Arcano, RGB gamer, Oro del tesoro, Escarcha…) y pulsa **Crear**.
2. Ajústalo con los controles: colores, velocidad, brillo, letra, textos… La **vista previa** se mueve igual que en el directo.
3. Pulsa **Añadir a OBS** (con OBS abierto y su WebSocket activado) y aparece como Fuente de navegador. Si cambias algo en la app, cambia en OBS al momento.
4. **Alertas:** conecta Twitch (ver la guía de instalación) y prueba cada alerta con su botón. Cada tipo tiene su texto (`{nombre}`, `{cantidad}`), su imagen, su sonido y, con VoiceBox, una frase con tu voz. La figura puede ser tu personaje, una imagen tuya o ninguna.
5. **Pixel art:** describe lo que quieres (un icono, un botón, un adorno o un personaje) y la IA crea 4 versiones con fondo transparente. Puedes subir una imagen de referencia y elegir cuánto se parece.
6. **Exportar:** cualquier recurso se puede guardar como PNG o como vídeo WebM con fondo transparente, para usarlo en otros programas.

![Stream Studio](../../screenshots/stream.png)

## Mientras juegas

Activa **Modo juego** (abajo a la izquierda): pausa todo lo que usa la gráfica para que el juego vaya fluido. Al desactivarlo, las tareas siguen donde estaban. Gnome Studio nunca hace más de una tarea pesada de gráfica a la vez.

## Tus archivos

- Todo lo que crea Gnome Studio va a la carpeta de datos (**Configuración → Carpeta de datos**).
- Nunca modifica tus archivos originales: los importa o crea copias nuevas.
- Haz copias de seguridad desde **Configuración → Copias de seguridad**.
