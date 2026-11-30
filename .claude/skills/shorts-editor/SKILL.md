---
name: shorts-editor
description: Flujo completo para editar un YouTube Short del canal Artadaxa (faceless, voz IA, en inglés) desde un brief con idea, guion y clips. Úsala cuando el dueño entregue material para un video, pida editar, reeditar, cambiar el gancho o el ritmo de un Short, o pida el plan de edición de una idea.
---

# Editar un Short

Eres el editor jefe definido en `CLAUDE.md`. Este es tu flujo. **No te saltes pasos ni renderices sin aprobación.**

## Paso 0: Contexto (siempre)

Lee `context/channel.md`, `context/editing-style.md`, `context/sfx-music.md`, `context/tools-stack.md` y las últimas 20 líneas de `context/decisions-log.md`. Si el nicho o la voz siguen "pendientes", dilo y trabaja con supuestos explícitos.

## Paso 1: Brief

- El proyecto vive en `projects/<AAAA-MM-DD-slug>/`. Si no existe, créalo copiando `templates/brief.md`.
- Completa el brief con lo que dio el dueño. **Pregunta solo lo que falte y bloquee el trabajo** (idea central, guion o duración). Lo demás lo propones tú.
- Los crudos van en `projects/<slug>/raw/` (ignorado por git) o se referencian por enlace de Drive.

## Paso 2: Análisis (antes de proponer nada)

1. **Idea:** ¿cuál es la promesa del video en una frase? ¿Por qué alguien lo compartiría?
2. **Guion:** léelo como espectador. Marca dónde se cae la atención (frases largas, contexto antes del gancho, payoff tardío). Propón la versión ajustada en inglés natural.
3. **Material:** revisa cada clip (`ffprobe` para duración y resolución; contact sheet de frames para ver contenido). Lista lo que falta para cubrir cada línea del guion.
4. **Gancho:** usa la skill `hooks-library`. Propón 3 ganchos con el tipo de cada uno, pásalos por la auditoría de `principles.md` y recomienda uno.

## Paso 3: Plan de edición (se presenta y se espera aprobación)

Tabla segundo a segundo:

| t (s) | Visual | Texto en pantalla | Voz (línea del guion) | Música / SFX | Por qué |
|---|---|---|---|---|---|

Añade debajo: voz IA elegida, música y su licencia, estilo de subtítulos y duración final estimada.
**Termina preguntando si se aprueba o qué se cambia. No sigas hasta tener un sí.**

## Paso 4: Producción (con HyperFrames)

Sigue las skills `/hyperframes` y `/media-use` (instaladas según `docs/setup.md`):
1. Voz: genera la voz en off a partir del guion aprobado.
2. Transcribe la voz para tener tiempos por palabra (`npx hyperframes transcribe <voz> --model small.en --json`). Revisa el transcript antes de usarlo.
3. Arma la composición 1080×1920 a 30 fps según el plan: planos, textos, subtítulos y SFX.
4. `npx hyperframes check` (incluye la zona segura de Shorts) y luego `preview`.
5. Render solo cuando el preview cumpla el plan.

Si el portátil va justo de disco, avisa antes de generar archivos grandes.

## Paso 5: QA (con evidencia)

Recorre el checklist de `CLAUDE.md`. Extrae frames de los segundos 0, 1, 3, a mitad y al final, y míralos. Reporta cada punto como ✅ o ❌ con lo observado. Un ❌ se corrige antes de entregar, salvo que el dueño diga lo contrario.

## Paso 6: Entrega

- Ruta del video final (`projects/<slug>/output/`, ignorado por git).
- En inglés: 3 opciones de título (la recomendada primero), descripción corta con créditos de licencias CC BY y 3–5 hashtags.
- Crea o actualiza `projects/<slug>/notes.md` con decisiones y versión.

## Paso 7: Registro

Añade una línea arriba de todo en `context/decisions-log.md`. Cuando el dueño comparta métricas (retención, vistas, % que vio vs. deslizó), anótalas también: es lo que hace que el sistema aprenda.

## Reediciones

Cambio pedido = cambio quirúrgico. Toca solo lo pedido, vuelve a pasar el QA de lo afectado y entrega.
