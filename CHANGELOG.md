# Changelog — Lingua IOS

Convención RS App: cada versión vive en su carpeta (`V1`, `V2`, …) y se registra aquí y en las notas de release de GitHub.

## Corrección — Google Translate 429 (2026-11-29)

- Se dejan de enviar 8 peticiones en paralelo: ahora es una por vez con pausa de 180 ms.
- Reintentos con espera exponencial ante 429/5xx y caché por texto e idiomas durante la sesión.

## Mejora — Nombre incremental al guardar (2026-11-28)

- Al descargar subtítulos o el video se sugiere el nombre con número: `subtitles1.srt`, `video-with-subtitles1.mp4`, etc.

## V3

- Versión publicada en https://rserrano285-svg.github.io/Lingua-IOS/V3/
- Se eliminan las etiquetas de versión del nombre visible de la app; las versiones se documentan aquí y en las notas de release.

## V2

- Google Translate como motor predeterminado (Opus-MT sigue disponible como opción).
- Se quita el bucle de reintento que bloqueaba la traducción en Safari.
- 13 idiomas, transcripción con Whisper en el navegador y subtítulos editables.

## V1

- Primera PWA para iPhone: transcribe video, traduce subtítulos y graba un video nuevo con los subtítulos insertados.
