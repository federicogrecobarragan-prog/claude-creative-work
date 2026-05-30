# Claude for Creative Work — Guía + Prompt Packs

Referencia práctica de **Claude for Creative Work** (Anthropic, lanzado 28/04/2026) + prompt
packs listos para producción creativa por lotes. Basado en docs oficiales de Anthropic + Adobe.

> Claude for Creative Work NO es un Claude nuevo — es una capa de **9 conectores** que meten a
> Claude DENTRO de las herramientas que los creativos ya usan (Photoshop, Affinity, Blender,
> Ableton…). No cambias tu stack; Claude entra desde adentro como capa de orquestación y
> automatización. Construido sobre MCP (estándar abierto).

## Contenido

| Archivo | Qué |
|---------|-----|
| [guide/claude-for-creative-work.md](guide/claude-for-creative-work.md) | Guía completa: 9 conectores, 3 demos, 6 workflows oficiales Adobe, plan de 5 días |
| [prompts/batch-master.md](prompts/batch-master.md) | **Prompt master de batch processing** + 4 variaciones por caso de uso + 3 prompts de revisión post-batch |

## Cuándo usar esto

| Situación | Qué abrir |
|-----------|-----------|
| Procesar lotes de fotos (e-commerce, sets de cliente, content) | `prompts/batch-master.md` |
| Generar N versiones de un asset para redes (Reel/Story/Feed/Pinterest/X) | guide → Demo 01 (Adobe orquestado) |
| Aprender una herramienta creativa rápido (Blender/Ableton/Premiere) | guide → Demo 03 (tutor on-demand) |
| Setup desde cero | guide → Instalación 5 pasos + Plan de implementación 5 días |
| Workflows ya validados sin inventar prompts | guide → 6 workflows oficiales de Adobe |

## Lo que hace bien vs lo que NO

**Sí:** tareas repetitivas, batch processing, orquestación multi-tool, tutorial on-demand.
**No:** generar escenas 3D desde texto (usar Sora), reemplazar tu gusto/dirección de arte.

## Requisitos

- App de **escritorio** de Claude (no la web) → Cowork → Personal Plugins → buscar "creative".
- Suscripción activa al software de cada conector (Adobe CC, Affinity, etc.) — Claude usa tu
  licencia con autorización, no la reemplaza.

## Los 9 conectores (resumen)

Adobe Creative Cloud (50+ tools: PS/Premiere/Lightroom/Illustrator/InDesign/Express/Firefly) ·
Affinity by Canva · Blender · Autodesk Fusion · Ableton Live · Splice · SketchUp ·
Resolume Arena · Resolume Wire.

> Figma y DaVinci Resolve: ausentes del lanzamiento (Anthropic dijo que trabaja en sumarlos).
> Canva web es del pack Small Business, no de este; pero Claude Design exporta a Canva.

## Licencia

MIT (contenido derivado de docs públicas de Anthropic + Adobe). © Federico Greco Barragán
