# Sonido: voz, música y SFX

> Regla de oro: **todo audio tiene su licencia anotada** en el `brief.md` del proyecto (columna "Licencia").

## Voz IA (faceless)

Opciones a $0, en orden de preferencia *(por probar en el piloto)*:

| Opción | Cómo | Notas |
|---|---|---|
| Gemini TTS | HyperFrames `/media-use` con `provider: "gemini"` + clave gratis de Google AI Studio | Permite dirigir el estilo de lectura. La suscripción Gemini Pro **no** es lo mismo que la clave de API: se crea gratis aparte. Hay límites de uso. |
| Kokoro (local) | `npx hyperframes tts` | Corre en CPU, gratis e ilimitado. Calidad menor. |
| HeyGen Voice Turbo | HyperFrames con login gratis de HeyGen | 3 min al mes en el plan gratis. |

Voz elegida para el canal: **pendiente** (se fija en el piloto y no se cambia después, por coherencia de marca).

## Música

- Siempre **bajo la voz** (aprox. −18 a −24 dB respecto a la voz *(por calibrar)*).
- Fuentes a $0: catálogo de HeyGen vía HyperFrames (login gratis) y la Biblioteca de audio de YouTube Studio (sus términos aplican en YouTube).
- **Nunca** música comercial con copyright ni "sonidos virales" de TikTok descargados.

## SFX

- Fuentes a $0: Openverse vía HyperFrames `/media-use` (CC BY: hay que dar crédito en la descripción) y los SFX incluidos en HyperFrames.
- Uso típico *(por validar en la Fase 3)*: whoosh en los cambios de plano, pop cuando aparece un texto, riser antes del payoff.
- Biblioteca propia: `assets/sfx/`, con un `README.md` que diga origen y licencia de cada archivo.
