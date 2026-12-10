# Gnome Studio

**[English version](README.en.md)**

Estudio de producción audiovisual **local** para creadores de contenido gaming, para Windows 11. Escribe el guion, narra con tu voz clonada, monta un vídeo vertical con tu personaje animado y saca clips de tus partidas. Todo en tu PC: tus vídeos, tu voz y tus claves no salen de él.

Creado por [OcLuckTV](https://github.com/OcLuck). Este repositorio contiene los **instaladores**, la documentación y las capturas; el código fuente es privado.

![Panel principal](screenshots/dashboard.png)

## Qué hace

| Módulo | Para qué sirve |
|---|---|
| **Proyectos** | Cada vídeo es un proyecto con sus guiones, audios y medios. |
| **Editor de guiones** | Escribe o importa guiones. Un asistente de IA puede investigar el tema en internet y escribir un borrador que tú revisas y apruebas. |
| **Voice Studio** | Convierte el guion en narración con tu voz clonada (VoiceBox): varias tomas por frase, eliges la mejor y se monta sola. |
| **Visual Studio** | Genera fondos y escenas con IA en tu gráfica (ComfyUI). |
| **Video Studio** | Monta el vídeo vertical (9:16) por escenas: tu personaje mueve la boca con la voz, con subtítulos y efectos. |
| **Gnome Clipper** | Busca los mejores momentos de tus grabaciones de OBS (por volumen, por lo que se dice o por marcas que pones en directo con una tecla) y los exporta en vertical. Tu grabación original nunca se toca. |
| **Analytics** | Estadísticas de YouTube, Twitch e Instagram, comparadas por cada 1.000 vistas, e ideas de contenido. |
| **Conexiones** | Tus claves de APIs, guardadas cifradas en tu PC, cada una con su guía paso a paso. |

**IA a tu elección:** local (gratis y privada, con Ollama), mixta (Claude investiga y contrasta fuentes; lo demás en tu PC) o comercial.

**Modo juego:** un botón pausa todo lo que usa la gráfica mientras juegas.

## Capturas

| | |
|---|---|
| ![Primera configuración](screenshots/setup.png) Primera configuración | ![Proyectos](screenshots/projects.png) Proyectos |
| ![Editor de guiones](screenshots/scripts.png) Editor de guiones con IA | ![Voice Studio](screenshots/voice.png) Voice Studio |
| ![Video Studio](screenshots/video.png) Video Studio | ![Gnome Clipper](screenshots/clipper.png) Gnome Clipper |
| ![Visual Studio](screenshots/visual.png) Visual Studio | ![Analytics](screenshots/analytics.png) Analytics |
| ![Conexiones](screenshots/connections.png) Conexiones | ![Configuración](screenshots/settings.png) Configuración |

## Descargar

Descarga el instalador `Gnome Studio_x.y.z_x64-setup.exe` de la [última versión](../../releases/latest).

- [Guía de instalación](docs/es/INSTALACION.md)
- [Guía de uso](docs/es/USO.md)

## Requisitos

- Windows 10 u 11 de 64 bits.
- Recomendado: gráfica NVIDIA con 8 GB de memoria o más (para la voz, las imágenes y la IA local). Sin ella, la app funciona, pero esas partes van lentas o no están disponibles.
- Unos 2 GB para la app y sus programas básicos; hasta 25 GB si instalas todo lo opcional con sus modelos.

## Actualizaciones

La app avisa cuando hay una versión nueva aquí. Instálala encima: tus proyectos y ajustes se conservan.
