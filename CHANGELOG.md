# Cambios

🇦🇷 **Español** · [🇬🇧 English](CHANGELOG.en.md)

Todas las versiones publicadas, de la más nueva a la más vieja. El formato sigue
[Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y las versiones,
[versionado semántico](https://semver.org/lang/es/).

## [1.1.0] — 2026-12-22

- Ahora se puede elegir la calidad: al pegar el enlace aparecen las disponibles,
  agrupadas como en YouTube y con sus fps (2160p60, 1080p, 720p…).
- De cada una muestra resolución, fps, tamaño y si hace falta convertir.
- En las playlists se elige una calidad máxima para todos los videos.
- Las calidades aparecen en unos 5 segundos en vez de 15 (la primera vez tarda más).
- Mientras busca las calidades muestra un indicador y espera para descargar.
- Corrige el parpadeo de los datos durante la descarga.
- Avisa cuando YouTube limita un video a 1080p.
- Si no elegís nada, sigue bajando la mejor.

## [1.0.2] — 2026-12-22

- Corrige las descargas que YouTube bloqueaba con su control antibots. En los videos
  afectados la calidad puede quedar limitada a 1080p.
- Incluye QuickJS, el motor de JavaScript que yt-dlp necesita para YouTube.
- Consulta cada video una sola vez antes de bajarlo.
- El aviso del control antibots ya no dice que el video es privado.
- yt-dlp actualizado a 2026.12.12.

## [1.0.1] — 2026-11-20

- yt-dlp actualizado a 2026.10.26 para seguir los cambios de YouTube.
- Las compilaciones ahora usan siempre la última versión de yt-dlp.

## [1.0.0] — 2026-11-20

Primera versión pública.

- Descarga en la máxima calidad disponible, incluido 4K.
- Entrega MP4 en H.264 o H.265 listo para editar en Premiere Pro.
- Convierte solo cuando hace falta, con la placa de video (NVIDIA, Intel o AMD) y
  respaldo automático al procesador.
- Descarga de playlists completas.
- Progreso real con velocidad, tiempo restante y botón para detener.
- Actualización automática: avisa cuando hay una versión nueva y se instala sola.

[1.1.0]: https://github.com/aldomrodriguez/tube-downloader/releases/tag/v1.1.0
[1.0.2]: https://github.com/aldomrodriguez/tube-downloader/releases/tag/v1.0.2
[1.0.1]: https://github.com/aldomrodriguez/tube-downloader/releases/tag/v1.0.1
[1.0.0]: https://github.com/aldomrodriguez/tube-downloader/releases/tag/v1.0.0
