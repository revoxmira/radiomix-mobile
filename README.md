# RadioMix

Web para el móvil con emisoras de radio españolas que se ven en directo desde el estudio, con cámara.

## Cómo usarla

Abre `index.html` en el navegador del móvil, o publica el repositorio con GitHub Pages. Toca una emisora y se abre su vídeo en directo.

## Emisoras

Las emisoras con vídeo directo (HLS) están en `stations.json` y en `radios-estudios-directo.m3u`. Verificadas el 8 de diciembre de 2026:

- RNE Radio Nacional: verificado en directo.
- RNE Accesible: verificado a nivel de lista, 720p.
- Radio 5 RNE: verificado a nivel de lista, 720p.
- Radio 3 RNE: radiovisión continua «Radio 3 Webcam» en RTVE Play. Se abre en su página oficial; pide cuenta registrada y no se encontró ningún enlace directo .m3u8 expuesto, así que no va en el reproductor ni en la lista M3U.
- CMM Radio CLM Visual: verificado a nivel de lista.
- Esport3 - Tot Costa: sin comprobar por bloqueo geográfico desde el equipo de verificación. Solo funciona desde España.
- esRadio y Radio Marca: en directo en YouTube, se abren en la app de YouTube.
- Onda Cero, COPE y Cadena SER: programas en vídeo en directo en su canal oficial de YouTube, por programas, no como un directo continuo único. Se abren en YouTube.
- À Punt Ràdio: tiene radio visual en el estudio y algunos programas se ven por streaming en su web y app, pero no se encontró un directo continuo con cámara solo de la radio. Se abre en su web oficial.

Las señales de RTVE solo funcionan desde España.

## Archivos

- `index.html`: la web para el móvil, con el reproductor de vídeo.
- `stations.json`: la lista de emisoras, con su enlace, su estado y sus notas.
- `radios-estudios-directo.m3u`: la misma lista en formato M3U, para TiviMate.
