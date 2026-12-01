# SCANPDF

Aplicación web móvil (HTML + JavaScript, sin dependencias ni compilación) para escanear documentos, recortarlos, aplicar filtros, crear un PDF, compartirlo y guardarlo.

## Publicar en GitHub Pages
1. Sube el contenido de esta carpeta a la raíz de un repositorio.
2. En *Settings → Pages*, elige *Deploy from a branch*, rama `main`, carpeta `/ (root)`.
3. Abre la URL `https://TU_USUARIO.github.io/TU_REPO/` en el móvil (HTTPS es necesario para la cámara).

## Probar en local
Con la cámara hace falta `https` o `localhost`:

    python3 -m http.server 8000

y abre `http://localhost:8000`.

## Estructura
- `index.html`: app completa (interfaz, procesamiento de imagen, generación de PDF, compartir y guardar).
- `manifest.webmanifest` y `assets/`: iconos y metadatos para «Añadir a pantalla de inicio».

## Limitaciones
- Compartir usa el menú nativo (Web Share API); no se puede elegir WhatsApp, Gmail o Bluetooth directamente desde una web.
- Guardar en Descargas usa `showSaveFilePicker` si existe; si no, inicia una descarga normal.
- Sin service worker: no funciona sin conexión ni es instalable como PWA completa. Para una app nativa, usar Capacitor o React Native.
