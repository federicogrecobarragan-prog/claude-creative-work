# BATCH — Prompt Master para Procesamiento por Lotes

Cien fotos, un solo prompt. Para procesar lotes enteros de fotos en **Affinity by Canva** vía
Claude for Creative Work — aplicar presets de marca, redimensionar a múltiples plataformas,
renombrar sistemáticamente, exportar a formatos específicos. Todo en una pasada.

**Requiere:** plugin Claude for Creative Work + conector de Affinity by Canva activo.

## Cómo usarlo
1. Prepará tu carpeta con todas las fotos en una sola ubicación.
2. Copiá el prompt master de abajo.
3. Completá los corchetes con tus especificaciones reales.
4. Pegá en Claude con el conector de Affinity activo.
5. Revisá los outputs antes de mandar al cliente.

---

## Prompt master

```
Actúas como un asistente de producción creativa con acceso a Affinity by Canva.
Voy a darte una carpeta de archivos y necesito que ejecutes un batch processing completo.

CARPETA DE ORIGEN: [RUTA O NOMBRE DE LA CARPETA EN AFFINITY].
CANTIDAD APROXIMADA DE ARCHIVOS: [NÚMERO].
TIPO DE ARCHIVO ORIGEN: [JPG / PNG / RAW / PSD / etc.].

PROCESAMIENTO REQUERIDO:
(1) Aplicar preset de marca: [DESCRIBE EL PRESET — saturación, contraste, paleta de color,
    sombras, highlights, o el nombre del preset si ya está guardado en Affinity].
(2) Renombrar archivos siguiendo el patrón: [PATRÓN — ej: producto-001, producto-002,
    o cliente-fecha-numero].
(3) Exportar en estos formatos y tamaños:
    [FORMATO 1: ej. PNG 1080x1080 para Instagram],
    [FORMATO 2: ej. JPG 1200x630 para Facebook],
    [FORMATO 3: ej. WEBP 800x800 para web].

CARPETAS DE DESTINO: una subcarpeta separada por cada formato.

INSTRUCCIONES ESPECIALES:
(a) Si un archivo tiene resolución insuficiente para algún formato, márcalo en una lista
    aparte y NO lo proceses con upscaling forzado.
(b) Si detectas archivos duplicados (por contenido, no por nombre), avísame antes de procesarlos.
(c) Al terminar, devuélveme un reporte: cantidad total procesada, cantidad descartada por baja
    resolución, cantidad de duplicados detectados, y tiempo estimado de procesamiento.
```

**La clave está en las instrucciones especiales (a/b/c).** Sin ellas, Claude mete upscaling
forzado y archivos repetidos en el output. Con ellas, entrega un set limpio listo para subir.

---

## Variaciones por caso de uso

Pegá estas líneas en el prompt master, reemplazando o complementando las instrucciones.

### E-commerce / fotos de producto
```
Cada foto debe quedar con fondo blanco puro (#FFFFFF), producto centrado con margen del 10%
por lado, sombra suave a 45 grados con opacidad 20%. Exportar en tres tamaños:
2000x2000 (Amazon main), 1200x1200 (Shopify), 800x800 (mobile). Mantener relación de aspecto
cuadrada en todas.
```

### Contenido para redes sociales
```
De cada foto genera cinco versiones: Instagram Reel 1080x1920 vertical, Instagram Story
1080x1920, Instagram Feed 1080x1080 cuadrado, Pinterest 1000x1500 vertical, Twitter/X 1200x675
horizontal. Aplica la paleta de marca: primarios [HEX], secundarios [HEX], texto [HEX].
Mantén el sujeto principal centrado en cada recorte.
```

### Fotos para cliente / sesión profesional
```
Aplicar mi preset LUT guardado como [NOMBRE DEL PRESET]. Watermark invisible con metadata de
copyright en EXIF. Exportar dos versiones: una web (JPG 2048px lado largo, calidad 80) y una
print (TIFF 300dpi, sin compresión). Organizar en subcarpetas: web/ y print/.
```

### Assets para pitch o presentación
```
De cada imagen, generar cuatro versiones: thumbnail 320x180 para índice, slide 1920x1080 para
presentación, hero 2400x1350 para portada de documento, y print A4 horizontal a 300dpi.
Aplicar leve viñeteado oscuro en bordes para mejorar legibilidad cuando se proyecta.
```

---

## Ajustes post-batch (3 prompts de revisión)

Después de que Claude devuelve el lote, estos 3 ajustes casi siempre valen la pena antes de
mandar al cliente.

### Ajuste 01 · Control de calidad
```
Revísame los archivos del batch que acabas de procesar. Identifica: archivos con artefactos
visibles de compresión, archivos donde el preset de marca quedó muy fuerte o muy débil,
archivos donde el sujeto quedó descentrado en el recorte. Devuélveme una lista de los que
requieren retoque manual.
```

### Ajuste 02 · Consistencia de marca
```
Compará los outputs del batch contra mi brand guide (que ya conoces, o adjunto abajo). Marca
las inconsistencias visuales: color que se corrió, tipografía mal aplicada, márgenes
diferentes, o cualquier elemento que rompa la coherencia visual del set.
```

### Ajuste 03 · Metadatos y SEO
```
Para el lote final, generame el alt-text descriptivo de cada imagen (máximo 125 caracteres,
optimizado para SEO con las keywords [LISTA DE KEYWORDS]), el nombre de archivo SEO-friendly
(sin espacios, palabras clave separadas por guiones), y los tags relevantes para Instagram
y Pinterest.
```
