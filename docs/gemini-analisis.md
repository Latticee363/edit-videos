# Analizar referencias con Gemini y NotebookLM

Para cuando Claude no pueda ver el video (por ejemplo, desde la nube). El resultado se pega en el chat con Claude, que lo guarda en `examples/<slug>/analysis.md` y en la biblioteca de ganchos, con la fuente "análisis Gemini del dueño".

## Qué herramienta para qué

| Herramienta | Ve | Sirve para |
|---|---|---|
| **Gemini** (app, con el enlace de YouTube) | Imagen y audio | Desarmar un video: gancho visual, cortes, subtítulos, SFX |
| **NotebookLM** | Solo la transcripción de YouTube, más los PDF y textos que subas | Cruzar muchos videos y estudios: patrones de ganchos, psicología del consumidor |
| **Reel de Instagram** | Gemini no lo abre por enlace | Descárgalo en el celular y súbelo como archivo a Gemini |

## Prompt para Gemini (un video a la vez)

Crea un **Gem** con este texto como instrucciones y luego solo pégale los enlaces:

```
Eres analista de retención de YouTube Shorts. Analiza el video que te doy y responde EXACTAMENTE con este formato, en español, pero copia en inglés, literal, todo lo que se dice o se lee en pantalla. Si algo no lo puedes ver o no estás seguro, escribe "no visible" o "no seguro"; no inventes.

# <título del video>
Fuente: <enlace> · Canal: <nombre> · Vistas: <si se ven> · Duración: <s>

## Gancho
- Visual frame 0–1 s (qué se ve exactamente):
- Verbal (transcripción exacta de la primera frase):
- Texto en pantalla en el primer segundo:
- Tipo de gancho (curiosidad, contradicción, número/lista, resultado primero, advertencia, escala, historia in medias res, pregunta directa u otro):
- Segundo en que llega el payoff:

## Ritmo
- Número aproximado de cortes / duración media por plano:
- Cada cuánto cambia algo (corte, zoom, texto, SFX):

## Subtítulos y texto
- Palabras por grupo, color, palabra resaltada, posición, estilo de fuente:

## Audio
- Voz (humana / IA, tono, velocidad), música (estilo, energía), SFX y en qué momentos:

## Estructura
- Tramos con tiempos (gancho / desarrollo / payoff / cierre):

## Por qué retiene
- 3 mecanismos psicológicos concretos que usa, cada uno con el momento exacto del video:

## Qué técnica copiaríamos (sin copiar el contenido)
```

## Notebook en NotebookLM: "Artadaxa – Ganchos y atención"

Fuentes sugeridas:
1. Los enlaces de YouTube de referencia.
2. Libros o PDF sobre psicología del consumidor, persuasión y atención que tengas o consigas legalmente.
3. Los análisis de Gemini, pegados como texto.

Preguntas útiles:
- "¿Qué patrones de gancho se repiten en estas fuentes? Cita la fuente de cada uno."
- "¿Qué principios de psicología del consumidor explican por qué funcionan? Cita la página o el minuto."

Pégale a Claude las respuestas **con sus citas**. Claude solo registra como respaldado lo que tenga fuente.
