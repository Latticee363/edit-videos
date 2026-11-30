---
name: reference-analysis
description: Desarmar un Short viral de referencia (gancho, ritmo de cortes, subtítulos, SFX, música, estructura) con rea-video y guardar lo aprendido en examples/ y en la biblioteca de ganchos. Úsala cuando el dueño comparta un enlace o archivo de un video que le gustó, pida "analiza este video", "cómo está hecho" o "qué gancho usa", o para la Fase 3 de estudio de referencias.
---

# Analizar una referencia

Objetivo: **aprender estructura, ritmo y ganchos**, no copiar. Nunca reutilices clips, voz, música ni marca de la referencia.

## 1. Conseguir el video

- Archivo local del dueño → cópialo a `examples/<slug>/ref.mp4` (ignorado por git).
- Enlace → descárgalo con `yt-dlp` **solo para análisis local** y guarda en `source.md` el enlace, el canal y las vistas si se ven.
- Si la descarga falla o no es posible, pide al dueño el archivo.

## 2. Desarmarlo con rea-video

Sigue la skill de rea-video (instalada según `docs/setup.md`):
```bash
rea-video decompose examples/<slug>/ref.mp4 -o examples/<slug>/out --lang en --ocr-lang en
rea-video summary examples/<slug>/out/breakdown.json
```
- Con clave gratis de Gemini configurada (`--env-file` + `--vlm`), el análisis es más preciso.
- Como puedes ver imágenes, haz siempre la revisión visual (`rea-video review` / `apply-review`) de los planos con baja confianza.
- Lee `out/VIDEO.md` primero y luego solo las capas que necesites (`video/timeline.md`, `rhythm.md`, `packaging.md`, audio). No leas `breakdown.json` completo.

## 3. Guardar lo aprendido

Crea `examples/<slug>/analysis.md` (esto sí va a git):

```markdown
# <título o descripción corta>
Fuente: <enlace> · Canal: <nombre> · Vistas: <si se ven> · Duración: <s>

## Gancho
- Visual frame 0–1 s:
- Verbal (transcripción exacta):
- Tipo (de hooks-library):
- Segundos hasta el payoff:

## Ritmo
- N.º de planos / duración media por plano:
- Beats (cada cuánto cambia algo):

## Subtítulos y texto
- Palabras por grupo, fuente aprox., color, resaltado, posición:

## Audio
- Voz (humana / IA), música (estilo, BPM), SFX y en qué momentos:

## Estructura
- Tramos con tiempos:

## Qué copiamos (la técnica) / qué no (el contenido)
```

## 4. Alimentar el sistema

- Añade el gancho a `.claude/skills/hooks-library/hooks.md` (tabla "Ganchos de referencias analizadas").
- Si 3 o más referencias del nicho coinciden en algo (ritmo, estilo de subtítulos, uso de SFX), propón actualizar `context/editing-style.md`. **Propón; no lo cambies sin aprobación.**
