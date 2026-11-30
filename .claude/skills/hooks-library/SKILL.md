---
name: hooks-library
description: Biblioteca de ganchos, estructuras de retención, CTAs y títulos para Shorts en inglés del canal Artadaxa. Úsala para escribir o elegir el gancho de un video, estructurar un guion para retención, escribir títulos o CTAs, o cuando el dueño comparta notas o referencias sobre ganchos que vio.
---

# Biblioteca de ganchos

Se alimenta de tres fuentes, en este orden de confianza:
1. **Métricas propias** del canal (`context/decisions-log.md`): lo que de verdad retuvo.
2. **Referencias analizadas** (`examples/<slug>/analysis.md`, generadas con la skill `reference-analysis`).
3. **Notas e ideas del dueño** (`ideas/notas/`).

Los patrones base de abajo son **hipótesis de partida**: se marcan como validados solo cuando una de las tres fuentes los respalda. No inventes porcentajes ni "estudios".

## Cómo usarla

1. Lee `hooks.md` (catálogo) y filtra por el nicho actual (`context/channel.md`).
2. Para cada video, propone **3 ganchos de tipos distintos** y recomienda uno con el porqué.
3. Cada gancho tiene dos capas que deben funcionar juntas:
   - **Visual (frame 0–1 s):** lo que se ve, que debe entenderse sin sonido.
   - **Verbal (primera frase de la voz):** máx. ~10 palabras en inglés.
4. Revisa que el video **cumpla la promesa** del gancho. Si no la cumple, cambia el gancho.

## Cómo crece

- Tras analizar una referencia: agrega su gancho a `hooks.md` con el tipo, la transcripción exacta, qué se ve y la fuente (`examples/<slug>`).
- Cuando el dueño comparta notas: resúmelas en `hooks.md` citando el archivo de `ideas/notas/` de donde salen.
- Con métricas propias: marca el gancho como ✅ validado o ❌ descartado y escribe el dato.

Archivos: `principles.md` (reglas R1–R8, principios psicológicos y **auditoría obligatoria del gancho**), `hooks.md` (tipos y ganchos literales), `structures.md` (estructuras de guion), `ctas-titles.md` (cierres y títulos).
