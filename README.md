# Canchita 13 ⚽

Juego de fútbol web preparado como PWA para instalar en Android, iPhone o computadora.

## Publicación
Este repositorio incluye un flujo de GitHub Actions para publicar la aplicación en GitHub Pages. La primera publicación se inicia al guardar el flujo de trabajo; la URL aparecerá en **Settings → Pages** y en la ejecución de Actions.

## Instalar en el celular
1. Abrí la URL publicada con Chrome en Android.
2. Abrí el menú ⋮ y elegí **Instalar aplicación** o **Agregar a pantalla principal**.
3. Abrí Canchita 13 desde el nuevo icono.

La primera carga necesita internet; después se guarda el juego para poder abrirlo sin conexión. El modo online sí necesita internet.

## Archivos
- `source/Canchita13.html.gz`: código completo del juego comprimido.
- `index.html`: cargador web que descomprime y abre el juego.
- `manifest.webmanifest`, `sw.js` e `icons/`: instalación y caché PWA.

## Funciones conservadas
- Fútbol 5, 7 y 11; partidos locales, carrera, copas y vistas 2D/3D.
- IA táctica: desmarques, apoyos, líneas de pase, presión y bloque defensivo.
- Sala online experimental mediante PeerJS/WebRTC.

**Nota del online:** ambos jugadores necesitan internet y abrir la misma versión publicada. Algunas redes restrictivas pueden necesitar un servidor TURN, que todavía no está configurado.
