# Gnome Studio

**[English version](README.en.md)**

Estudio de producción audiovisual **local** para creadores de contenido gaming, para Windows 11. Escribe el guion, narra con tu voz clonada, monta un vídeo vertical u horizontal con tu personaje animado, saca clips de tus partidas y prepara tus directos con marcos, pantallas y alertas animadas. Todo se hace en tu PC. Solo sale de él lo que tú decidas: los vídeos que publiques con Distribución y lo que envíes a una IA de pago.

Creado por [OcLuckTV](https://github.com/OcLuck). Este repositorio contiene los **instaladores**, la documentación y las capturas; el código fuente es privado.

![Panel principal](screenshots/dashboard.png)

## Qué hace

| Módulo | Para qué sirve |
|---|---|
| **Proyectos** | Cada vídeo es un proyecto con sus guiones, audios y medios. |
| **Editor de guiones** | Escribe o importa guiones. Un asistente de IA puede investigar el tema en internet y escribir un borrador que tú revisas y apruebas. |
| **Voice Studio** | Convierte el guion en narración con tu voz clonada (VoiceBox): varias tomas por frase, eliges la mejor y se monta sola. |
| **Visual Studio** | Genera fondos y escenas con IA en tu gráfica (ComfyUI). |
| **Video Studio** | Monta el vídeo vertical (9:16) u horizontal (16:9) por escenas: tu personaje mueve la boca con la voz, con subtítulos y efectos. |
| **Gnome Clipper** | Busca los mejores momentos de tus grabaciones de OBS (por volumen, por lo que se dice o por marcas que pones en directo con una tecla) y los exporta en vertical u horizontal. Tu grabación original nunca se toca. |
| **Distribución** | Publica tus vídeos en TikTok y X con tu cuenta gratuita de Buffer: textos por red, calendario, aprobación manual y confirmación con el enlace. |
| **Analytics** | Estadísticas de YouTube, Twitch e Instagram, comparadas por cada 1.000 vistas, e ideas de contenido. |
| **Stream Studio** | Marcos de cámara, barras, pantallas («Empezamos pronto»…) y alertas de Twitch animadas, con tu personaje o tus imágenes, sonidos y tu voz. Pixel art con IA y exportación a PNG o WebM transparente. Se añaden a OBS con un botón. |
| **Conexiones** | Tus claves de APIs, guardadas cifradas en tu PC, cada una con su guía paso a paso. |

Explicación detallada de cada módulo, con capturas y lo que necesita: **[Los módulos](docs/es/MODULOS.md)**.

## Elige qué instalar

No hace falta usarlo todo. Al instalar eliges **Completo**, **Streamer** (solo Stream Studio y Analytics, mucho más ligera) o los módulos que quieras, y lo puedes cambiar después en Configuración sin perder nada.

![Elegir los módulos](screenshots/modules.png)

**IA a tu elección:** local (gratis y privada, con Ollama), de pago (Claude, ChatGPT o Gemini) o una mezcla: cada papel del asistente (investigador, guionista, director creativo, revisor, ilustrador) puede usar una IA distinta, y ves cuánto cuesta más o menos cada vídeo.

**Modo juego:** un botón pausa todo lo que usa la gráfica mientras juegas.

## Capturas

| | |
|---|---|
| ![Primera configuración](screenshots/setup.png) Primera configuración | ![Proyectos](screenshots/projects.png) Proyectos |
| ![Editor de guiones](screenshots/scripts.png) Editor de guiones con IA | ![Voice Studio](screenshots/voice.png) Voice Studio |
| ![Video Studio](screenshots/video.png) Video Studio | ![Gnome Clipper](screenshots/clipper.png) Gnome Clipper |
| ![Visual Studio](screenshots/visual.png) Visual Studio | ![Analytics](screenshots/analytics.png) Analytics |
| ![Stream Studio](screenshots/stream.png) Stream Studio | ![Alertas de Twitch](screenshots/stream-alerts.png) Alertas de Twitch |
| ![Pantalla completa](screenshots/stream-screen.png) Pantalla «Empezamos pronto» | ![Versión Streamer](screenshots/modules-streamer-install.png) Versión Streamer: solo los programas que usa |
| ![Distribución](screenshots/distribution.png) Distribución: preparar un vídeo | ![Cola y calendario](screenshots/distribution-queue.png) Distribución: cola y calendario |
| ![Conexiones](screenshots/connections.png) Conexiones | ![Configuración](screenshots/settings.png) Configuración |

## Descargar

Descarga el instalador de la [última versión](../../releases/latest):

- `GnomeStudio_x.y.z_x64-setup.exe`: la versión completa.
- `GnomeStudio-Streamer_x.y.z_x64-setup.exe`: la versión para streamers (solo Stream Studio y Analytics). Es el mismo programa: puedes activar los demás módulos cuando quieras.

- [Guía de instalación](docs/es/INSTALACION.md)
- [Guía de uso](docs/es/USO.md)
- [Los módulos](docs/es/MODULOS.md)

## Requisitos

- Windows 10 u 11 de 64 bits.
- Recomendado: gráfica NVIDIA con 8 GB de memoria o más (para la voz, las imágenes y la IA local). Sin ella, la app funciona, pero esas partes van lentas o no están disponibles.
- Unos 2 GB para la app y sus programas básicos; hasta 25 GB si instalas todo lo opcional con sus modelos. La versión Streamer funciona solo con la app y OBS: el resto es opcional.

## Actualizaciones

La app avisa cuando hay una versión nueva aquí. Instálala encima: tus proyectos y ajustes se conservan.
