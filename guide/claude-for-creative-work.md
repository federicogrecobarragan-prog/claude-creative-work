# Claude for Creative Work — Guía Completa

Basado en docs oficiales de Anthropic + Adobe. Lanzado 28/04/2026.

## 1. Qué es

Expansión de Claude Cowork para trabajo creativo profesional. **Capa de 9 conectores** que meten
a Claude dentro de las herramientas que ya usás. No cambiás tu stack — Claude entra desde adentro
como orquestación + automatización. Sobre MCP (estándar abierto).

**Incluye:** 9 conectores oficiales · Adobe expone 50+ tools · 6 workflows pre-armados de Adobe ·
acceso académico gratis (RISD, Ringling, Goldsmiths) · Claude Design (separado, exporta a Canva).

**Lo que NO hace (honesto):** no genera escenas 3D desde texto en Blender (eso es Sora). No
reemplaza tu gusto ni dirección de arte. Sí: tareas repetitivas, batch, orquestación multi-tool,
tutor on-demand.

## 2. Instalación (5 pasos, ~2 min, Mac/Windows)

1. **Abrir Cowork** — app de escritorio de Claude (no web) → "Cowork" en sidebar.
2. **Personal Plugins** — Customize → "+" al lado de Personal Plugins.
3. **Buscar "creative"** — aparece el pack con los 9 conectores.
4. **Instalar** pack completo o conectores individuales según tu stack.
5. **Conectar tu cuenta** del software original (requiere suscripción activa — Claude usa la
   licencia con autorización, no la reemplaza).

## 3. Los 9 conectores

| # | Conector | Qué hace | Para quién |
|---|----------|----------|------------|
| 1 | **Adobe for Creativity** | 50+ tools CC (Photoshop, Premiere, Lightroom, Illustrator, InDesign, Express, Firefly). Claude decide qué tool usar. | Diseñadores, video editors, content creators con CC |
| 2 | **Affinity by Canva** | Batch image adjustments, layer renaming, file export. Features custom in-app. | Producción en serie: e-commerce, sets cliente, content batches |
| 3 | **Blender** | Interfaz NL a la Python API. Scripts de automatización, debug de escenas, explica features. | Artistas 3D (automatizar lo repetitivo; NO genera escenas desde texto) |
| 4 | **Autodesk Fusion** | Crea/modifica modelos 3D por conversación. | Ingenieros, industrial designers, CAD |
| 5 | **Ableton Live** | Grounds respuestas en docs de Live/Push. Tutor de producción musical. | Productores que aprenden Ableton |
| 6 | **Splice** | Búsqueda NL de samples. | Productores con Splice |
| 7 | **SketchUp** | Modelado 3D conversacional. | Arquitectos, interioristas |
| 8 | **Resolume Arena** | Control conversacional VJing/proyecciones en vivo. | VJs, motion designers en eventos |
| 9 | **Resolume Wire** | Capa para el motor node-based de Resolume. Flujos generativos. | Artistas digitales de visuales generativos |

> **Ausentes:** Figma, DaVinci Resolve (en roadmap). Canva web = pack Small Business (no este).

## 4. Los 3 demos

### Demo 01 · Adobe orquestado desde un solo prompt
El headline del pack. Le das un objetivo en NL y Claude decide qué combinación de Photoshop/
Premiere/Lightroom/Firefly/Express usar.
```
Tengo esta foto de mi producto adjunta. Genérame las cinco versiones para redes sociales:
Instagram Reel 1080x1920 vertical, Instagram Story 1080x1920, Instagram Feed 1080x1080,
Pinterest 1000x1500, Twitter horizontal 1200x675. Todas con la paleta de mi marca:
primario [HEX], secundario [HEX]. Decide tú qué tools de Adobe usar — Photoshop para recortar,
Lightroom para color, Express para los exports finales.
```
Lo que tomaba 1 hora manual (5 apps) → 90 segundos. **Requiere:** Adobe CC activo.

### Demo 02 · Batch processing en Affinity
Carpeta de 80 fotos procesadas en una pasada. Versión completa + variaciones en
[prompts/batch-master.md](../prompts/batch-master.md). **Requiere:** Affinity by Canva pro.

### Demo 03 · Tutor on-demand dentro del software
Claude como tutor privado de Blender/Ableton/Fusion/Premiere, con docs oficiales como contexto,
sobre TU archivo real.
```
Estoy trabajando en este archivo de [Blender/Ableton/Fusion/Premiere] que adjunto. No entiendo
cómo funciona [CONCEPTO — modifier stack, compresión paralela, parametric constraint, color
grading curves]. Explicame: (1) qué hace exactamente, (2) cuándo conviene usarlo y cuándo no,
(3) demostrámelo aplicandolo directo a un elemento de mi archivo, paso a paso.
```
Curso online ~$300/4 semanas → duda específica resuelta en 2 min sobre tu archivo.

## 5. Los 6 workflows oficiales de Adobe

Pre-armados en developer.adobe.com/adobe-for-creativity — corren directo, sin inventar prompts.

1. **Resize para redes** — imagen → formatos IG/TikTok/Pinterest/X/YouTube, sujeto centrado.
2. **Retoque de productos** — fondo blanco, corrección color e-commerce, sombras consistentes.
3. **Generación de variantes** — diseño base → variantes de color/copy/layout para A/B testing.
4. **Batch processing** — mismo procesamiento a carpeta entera: filtros, watermark, rename, export.
5. **Edición de video corto** — video largo → vertical Reels/Shorts, subtítulos auto, música.
6. **Diseño de banners** — banners web/display en tamaños IAB (300x250, 728x90, 160x600) desde brief.

## 6. Plan de implementación (5 días)

| Día | Tarea | Tiempo |
|-----|-------|--------|
| Lun | Instalar Cowork + pack Creative Work completo | 15 min |
| Mar | Conectar Adobe + correr workflow 01 (resize redes) | 20 min |
| Mié | Demo 02 — batch processing de 30 fotos reales | 20 min |
| Jue | Demo 03 — Claude como tutor en tu herramienta más débil | 15 min |
| Vie | Ejecutar los 6 workflows oficiales + medir horas ahorradas | 30 min |

**Métrica del día 5:** horas ahorradas × tu tarifa horaria (o la del freelancer que ya no
contratás). Si supera $1000, el sistema ya está integrado.

## 7. Cierre

> Claude no reemplaza tu gusto ni tu mirada. Te libera del trabajo que no requiere ninguno de los
> dos — esas horas las invertís en lo único que un algoritmo no puede tocar: tu dirección creativa.
