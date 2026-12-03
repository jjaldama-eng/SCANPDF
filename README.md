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

## Encuadre y perspectiva
- En la cámara, la app detecta el documento en tiempo real por **formas** (bordes + rectas + mejor cuadrilátero) y también por contraste de color, y lo marca en verde.
- Tras capturar, se elige entre **Encuadre automático** o **Manual** (arrastrar esquinas).
- El recorte aplica una transformación de perspectiva (homografía), por lo que corrige la inclinación de la cámara. Si las proporciones se parecen a A4 o Carta, se ajustan a ellas.

## Limitaciones
- Además segmenta por **color real** (papel frente a fondo, en los tres canales) y calcula el cuadrilátero que rodea todo el papel, aunque el fondo sea de tono parecido.
- Los bordes se calculan con los tres canales de color y cada candidato se puntúa por cómo se parece su interior al papel y su exterior al fondo.
- Solo se aceptan cuadriláteros con las cuatro esquinas entre 70° y 95° (constante `ANG` en `index.html`).
- «Probar otro encuadre» recorre los encuadres alternativos detectados; si no hay ninguno, pasa a modo Manual y lo avisa.
- La detección necesita contraste entre papel y fondo; si falla, usa el modo Manual.
- Compartir usa el menú nativo (Web Share API); no se puede elegir WhatsApp, Gmail o Bluetooth directamente desde una web.
- Guardar en Descargas usa `showSaveFilePicker` si existe; si no, inicia una descarga normal.
- Sin service worker: no funciona sin conexión ni es instalable como PWA completa. Para una app nativa, usar Capacitor o React Native.
