# RadioMix

Web para el móvil con emisoras de radio españolas que se ven en directo desde el estudio, con cámara.

## Cómo usarla

Abre `index.html` en el navegador del móvil, o publica el repositorio con GitHub Pages. Toca una emisora y se abre su vídeo en directo.

## Emisoras

Las emisoras con vídeo directo (HLS) están en `stations.json` y en `radios-estudios-directo.m3u`. Verificadas el 8 de diciembre de 2026:

- RNE Radio Nacional: verificado en directo.
- RNE Accesible: verificado a nivel de lista, 720p.
- Radio 5 RNE: verificado a nivel de lista, 720p.
- CMM Radio CLM Visual: verificado a nivel de lista.
- Esport3 - Tot Costa: sin comprobar por bloqueo geográfico desde el equipo de verificación. Solo funciona desde España.
- esRadio y Radio Marca: en directo en YouTube, se abren en la app de YouTube.

Las señales de RTVE solo funcionan desde España.

## Archivos

- `index.html`: la web para el móvil, con el reproductor de vídeo.
- `stations.json`: la lista de emisoras, con su enlace, su estado y sus notas.
- `radios-estudios-directo.m3u`: la misma lista en formato M3U, para TiviMate.
