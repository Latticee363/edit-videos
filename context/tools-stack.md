# Herramientas y límites

## Portátil de trabajo

| Componente | Valor | Implicación |
|---|---|---|
| Equipo | HP EliteBook 830 G6, Windows 64 bits | — |
| CPU | Intel i5-8365U (4 núcleos / 8 hilos) | Render de Shorts de 30–60 s: unos minutos. Bien. |
| RAM | 16 GB | Suficiente para HyperFrames + FFmpeg. Docker con OpenShorts: justo, no recomendado. |
| GPU | Intel UHD 620 (sin NVIDIA) | **Nada de modelos IA pesados en local** (CosyVoice, generación de video, OpenShorts en Docker). |
| Disco | ~47 GB libres de 238 | **Cuello de botella.** Crudos en Google Drive; borrar renders viejos. |

## Stack a $0

| Tarea | Herramienta | Dónde |
|---|---|---|
| Edición, subtítulos animados, textos, render | HyperFrames (Apache 2.0) | Portátil (Node 22.19+, FFmpeg) |
| Transcripción con tiempos por palabra | `npx hyperframes transcribe` (whisper `small.en`) | Portátil |
| Voz IA | Gemini TTS / Kokoro (ver `sfx-music.md`) | API gratis / portátil |
| Análisis de Shorts de referencia | rea-video (Apache 2.0) | Portátil (Python 3.10+, FFmpeg) |
| Visión para el análisis (opcional) | Clave gratis de Gemini en rea-video | API gratis |
| Investigación, guiones, ganchos | Claude Pro, Gemini Pro | Chat |
| B-roll generado por IA | IAs chinas con plan gratis (p. ej. Kling, Hailuo; *verificar límites y términos de uso comercial de cada una*) | Web |
| Almacenamiento de crudos | Google Drive | Nube |

## Repos de referencia y qué tomamos de cada uno

| Repo | Uso |
|---|---|
| heygen-com/hyperframes | Motor de edición; skills `hyperframes`, `media-use`, `reverse-any-video` |
| JuneYaooo/rea-video | Desarmar Shorts virales: gancho, ritmo, SFX, subtítulos |
| mutonby/openshorts | Referencia de lógica de ganchos y clipping; flujo UGC (gancho → problema → solución → CTA) para la línea de empresas |
| multica-ai/andrej-karpathy-skills | Principios de trabajo del editor (en `CLAUDE.md`) |
| obra/superpowers | Ideas de brainstorming, plan antes de ejecutar y verificación antes de entregar (en `shorts-editor`) |
| ComposioHQ/awesome-claude-skills | Catálogo; útiles: `skill-creator`, `video-downloader`, `content-research-writer` |
| OSideMedia/higgsfield-ai-prompt-skill | Solo si algún día se paga Higgsfield. Archivado (nov. 2026) |
| QwenAudio/CosyVoice | Descartado por ahora: necesita GPU NVIDIA |
| Graphify-Labs/graphify, modelcontextprotocol/servers | Descartados: no aportan a este flujo |
