<div align="center">
  <img src="assets/snaptext-logo.svg" alt="SnapText Logo" width="96" height="96" />
  <h1>SnapText</h1>
  <p><strong>Copia, pega y edita cualquier carácter visible en tu pantalla — 100 % local y privado.</strong></p>
  <p><em>Copy, paste and edit any visible text from your screen — 100% local and private (ES / EN).</em></p>
  <p>
    Extrae texto al instante desde <strong>vídeos de YouTube</strong>, <strong>imágenes</strong>, <strong>PDFs bloqueados</strong>, <strong>diapositivas</strong>, <strong>programas de escritorio</strong> o <strong>tablas</strong> sin enviar tus datos a ningún servidor.
  </p>

  <p>
    <a href="https://github.com/sbbsergiobtc/snaptext/releases/latest"><strong>⬇️ Descargar SnapText Desktop (Windows)</strong></a>
    &nbsp;·&nbsp;
    <a href="https://chromewebstore.google.com/detail/snaptext/fgfeiljjankikfnlbobakchiinmondja?utm_source=github&utm_medium=readme&utm_campaign=repo_link"><strong>🌐 Instalar Extensión en Chrome Web Store</strong></a>
    &nbsp;·&nbsp;
    <a href="https://sbbsergiobtc.github.io/snaptext/"><strong>✨ Web Oficial (ES / EN)</strong></a>
  </p>
</div>

---

## Dos ediciones diseñadas para cada necesidad

| Característica | **SnapText Desktop (Windows)** | **SnapText Extensión (Chrome / Edge / Brave / Firefox / Safari)** |
| :--- | :--- | :--- |
| **Dónde captura** | **En todo Windows**: vídeos (YouTube, VLC, Teams), imágenes, PDFs bloqueados, programas de escritorio, ERPs, juegos o navegador | Dentro de **pestañas web**, o en ventanas externas mediante *SnapText Studio* / portapapeles (`Ctrl + V`) |
| **Motor OCR y velocidad** | **Windows OCR nativo** por defecto (ultra-rápido, 0 MB extra) + **Tesseract híbrido** para tablas + **Vision AI opcional** | **Tesseract WebAssembly (`tessdata_best`)** 100 % local con preprocesado adaptativo + **Vision AI opcional** |
| **Idiomas** | Interfaz en **Español / English** · Reconocimiento ES + EN | Interfaz y ficha en **Español / English** · Reconocimiento ES + EN |
| **Activación** | **Atajo global directo** (`Alt + Shift + S` o atajo personalizado) desde cualquier programa sin abrir el navegador | Manteniendo una tecla o combinación (ej. `Alt + C`) + arrastrar clic izquierdo en web, o desde el icono de la extensión |
| **Instalación y peso** | **Portable sin instalador** (compilación optimizada y ligera; no requiere permisos de administrador) | Instalación en 1 clic desde **Chrome Web Store** (Chrome, Edge, Brave); compilación multi-navegador también compatible con **Firefox** y **Safari** |
| **Privacidad** | **100 % local y offline** (ventanas con `sandbox: true` y modo privado **No guardar historial**) | **100 % local y offline** (modo privado **No guardar historial** y clave de IA opcional solo en almacenamiento local) |

---

## English Overview

- **SnapText Desktop (Windows):** System-wide screen text & table extractor with a customizable global shortcut (`Alt + Shift + S`). Powered by native **Windows OCR** (fast, 0 MB overhead) with hybrid local Tesseract table-cell rescue, Electron `sandbox: true`, optional **Do not save history** privacy mode, optional BYOK Vision AI (Gemini/OpenAI), and full **English / Spanish** UI.
- **SnapText Browser Extension:** Hold a key or custom combo (e.g. `Alt + C`) and drag over any webpage image, video, PDF, or locked spreadsheet to extract clean Markdown, Excel TSV, CSV, or plain text locally using WebAssembly (`tessdata_best`). Full **English / Spanish** localization.

---

## Ejemplos de uso

### 1. Extraer texto o apuntes pausados en un vídeo de YouTube
Pausa cualquier tutorial, charla o presentación en YouTube, pulsa tu atajo global y selecciona el área del vídeo: SnapText lo convierte al instante en texto limpio listo para pegar.

![Captura de texto desde un vídeo de YouTube con SnapText Desktop](assets/youtube-ocr-showcase.jpg)

### 2. Copiar datos de documentos y hojas bloqueadas en distintos formatos
Funciona incluso sobre hojas de Excel o Google Sheets protegidas contra copia (`Solo lectura`), permitiéndote elegir al instante entre **Markdown**, **Vista previa en tabla**, **Excel (TSV)**, **CSV** o **Texto**:

- **Formato Markdown:**
![Excel protegido extraído en formato Markdown](assets/excel-locked-showcase.jpg)

- **Formato Vista previa en tabla:**
![Excel protegido en formato Vista previa](assets/excel-locked-vista.jpg)

- **Formato Texto plano / tabulado:**
![Excel protegido en formato Texto](assets/excel-locked-texto.jpg)

### 3. Extraer solo una parte del texto dentro de cualquier imagen
También puedes seleccionar únicamente las líneas que te interesan dentro de una foto, cartel o documento en imagen y copiarlas directamente en formato **Texto**:

![Extraer parte del texto de una imagen en formato Texto](assets/image-partial-text-showcase.jpg)

---

## Descarga rápida — SnapText Desktop (Windows)

1. Ve a la sección **[Releases](https://github.com/sbbsergiobtc/snaptext/releases/latest)**.
2. Descarga **`SnapText.exe`** (ejecutable único portable) o **`SnapText-Desktop-v1.1.0-win-x64.zip`** (carpeta descomprimida recomendada en equipos corporativos).
3. Ábrelo y pulsa **`Alt + Shift + S`** (o tu atajo personalizado) en cualquier pantalla para capturar al instante.

> 💡 **Recomendación en el primer inicio:** activa el interruptor **Iniciar automáticamente con Windows** dentro de *Preferencias*. De este modo, SnapText arrancará silenciosamente en segundo plano junto al reloj cada vez que enciendas el ordenador, dejando tu atajo global siempre disponible al instante sin tener que abrir el programa manualmente cada día. Si trabajas con documentos confidenciales, también puedes activar **No guardar historial** (modo privado) en *Preferencias*.

> **Nota de Windows SmartScreen:** Al ser un ejecutable independiente sin firma digital corporativa, la primera vez Windows puede mostrar *"Windows protegió su PC"*; pulsa **Más información → Ejecutar de todas formas**.
