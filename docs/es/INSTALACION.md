# Guía de instalación

## 1. Instalar Gnome Studio

1. Descarga el instalador de la [última versión](../../../../releases/latest): `GnomeStudio_x.y.z_x64-setup.exe` (completa) o `GnomeStudio-Streamer_x.y.z_x64-setup.exe` (solo Stream Studio y Analytics). Es el mismo programa; solo cambia con qué módulos empieza.
2. Ábrelo. Windows puede mostrar «Windows protegió su PC» porque el instalador no está firmado: pulsa **Más información → Ejecutar de todas formas**.
3. Sigue el asistente. Se instala solo para tu usuario y no pide permisos de administrador. Crea un acceso directo en el escritorio y en el menú Inicio.

Si no tienes WebView2 (Windows 10 antiguo), el instalador lo descarga solo.

## 2. Primera configuración

La primera vez que abres la app aparece **Primera configuración**, en cuatro pasos. Puedes saltarla y volver cuando quieras desde el menú.

### Paso 1 · Qué vas a usar

Elige **Completo**, **Streamer** (solo Stream Studio y Analytics) o marca los módulos que quieras. Lo que no elijas no sale en el menú y sus programas no se piden en el paso siguiente. Se puede cambiar después en **Configuración** sin reinstalar ni perder nada. Qué hace cada módulo: [Los módulos](MODULOS.md).

![Elegir los módulos](../../screenshots/modules.png)

### Paso 2 · Instalar

Una lista con los programas que usan los módulos que elegiste; cada uno dice qué módulos lo usan. Pulsa **Instalar** en los que falten: se descargan de su web oficial (con winget, el instalador de Windows). Si Windows pide permiso, acéptalo.

Con todos los módulos (versión completa):

| Programa | ¿Hace falta? | Para qué |
|---|---|---|
| FFmpeg | **Necesario** | Cortar, unir y convertir vídeo y audio. |
| Node.js | **Necesario** | Renderizar los vídeos. |
| Motor de vídeo (Remotion) | **Necesario** | Las piezas que montan el vídeo del personaje. Instala antes Node.js. |
| Faster-Whisper | **Recomendado** | Convierte la voz en texto: subtítulos automáticos, buscar momentos en el Clipper por lo que se dice y comprobar que la voz dice el guion. Si haces vídeos con voz, no lo saltes. Instala Python 3.11 si no lo tienes y descarga el modelo (unos 5 GB, tarda un rato). |
| Ollama | Opcional | IA local en tu PC (modo local o mixto). |
| OBS Studio | Opcional (recomendado con Stream Studio) | Grabar y emitir; marcas en directo para el Clipper; tus marcos, alertas y pantallas de Stream Studio se añaden con un botón. |
| VoiceBox | Opcional (manual) | Clonar tu voz. Sigue los pasos que aparecen: descargar, abrir y crear tu voz. |
| ComfyUI | Opcional (manual) | Imágenes con IA. Necesita gráfica NVIDIA. Sigue los pasos que aparecen. |

En la versión **Streamer** no hay nada obligatorio: OBS sale como recomendado y lo demás es opcional (FFmpeg y Remotion para exportar a vídeo, VoiceBox para frases con tu voz en las alertas, Ollama y ComfyUI para el pixel art). Faster-Whisper ni aparece.

![Programas de la versión Streamer](../../screenshots/modules-streamer-install.png)

Lo que no instales aparece como **Pendiente** en su módulo; el resto funciona igual.

### Paso 3 · Configurar

- **Carpeta de datos:** donde se guardan tus proyectos (por defecto `%LOCALAPPDATA%\GnomeStudio\data`). Para usar otro disco, cambia `data_dir` en `gnome.config.json` y reinicia.
- **Tu personaje:** importa tu personaje como `.zip` (un `pack.json` con sus imágenes).
- **Proyecto de ejemplo:** crea un proyecto con un guion listo para probar todo el camino.
- **Conexiones:** abre la pantalla de claves.

### Paso 4 · Recursos

- **Modo de IA:** Local (gratis, en tu PC), Mixto (recomendado: Claude investiga y escribe los borradores; lo demás en tu PC) o Comercial.
- **Modelo local:** la app recomienda uno según la memoria de tu gráfica. Pulsa **Descargar y usar** (necesita Ollama abierto).

## 3. Conexiones (opcional)

En **Conexiones** pegas las claves de los servicios que quieras usar. Cada tarjeta tiene **¿Cómo la consigo?** con los pasos:

- **Claude:** para el modo de IA mixto o comercial. Clave de console.anthropic.com con crédito de prepago (céntimos por guion).
- **Tavily:** búsqueda web para la IA local. Gratis hasta 1.000 búsquedas al mes.
- **YouTube, Twitch, Instagram:** estadísticas en Analytics.
- **Twitch (alertas en directo):** con el ID y el secreto de tu aplicación de Twitch guardados, ve a Stream Studio, tarjeta **Twitch en directo**: copia la dirección que aparece, añádela en tu aplicación de dev.twitch.tv (URL de redirección OAuth) y pulsa **Iniciar sesión en Twitch**.
- **Buffer (publicar en TikTok y X):** crea una cuenta gratis en buffer.com, conecta allí tus redes y crea una clave en publish.buffer.com/settings/api con permisos de cuenta, publicaciones y archivos (`assets:write`). Gnome Studio nunca te pide las contraseñas de tus redes.
- **OBS:** contraseña del WebSocket para las marcas en directo.

Las claves se guardan cifradas con la protección de Windows: solo tu usuario puede leerlas.

## Actualizar

Cuando hay una versión nueva, la app muestra un aviso con el enlace. Descarga el instalador y ejecútalo: se instala encima y conserva tus proyectos, ajustes y claves.

## Copias de seguridad

En **Configuración → Copias de seguridad**, **Hacer copia ahora** guarda un `.zip` con tus proyectos, guiones, ajustes, claves cifradas y personajes (no los audios ni vídeos). Se conservan las 10 últimas.

## Desinstalar

Desde **Configuración de Windows → Aplicaciones**, o con «Desinstalar Gnome Studio» del menú Inicio. Tus datos en `%LOCALAPPDATA%\GnomeStudio\data` no se borran.

## Problemas frecuentes

- **«VoiceBox / Ollama / ComfyUI no responde»:** ábrelo y vuelve a intentarlo.
- **«La gráfica se ha quedado sin memoria»:** cierra el juego u otros programas que la usen, o activa el **Modo juego**.
- **Una alerta no suena en OBS:** en la Fuente de navegador, activa «Controlar audio mediante OBS» y sube su volumen en el mezclador.
- **La ventana se queda en «Arrancando el motor…»:** espera un minuto la primera vez. Si sigue, cierra y vuelve a abrir la app.
