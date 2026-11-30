# edit-videos

Sistema de producción de **YouTube Shorts en inglés** para el canal **Artadaxa**: faceless, voz IA, presupuesto $0.
Claude actúa como editor jefe con el contexto y las skills de este repo.

## Cómo se usa

1. Instala lo necesario en el portátil: [`docs/setup.md`](docs/setup.md).
2. Abre el repo en VS Code con Claude Code.
3. Pídele, por ejemplo:
   - "Analiza este Short: <enlace>" → skill `reference-analysis`
   - "Dame 10 ideas de videos" → skill `niche-research`
   - "Edita este video, aquí está el brief" → skill `shorts-editor`

## Estructura

```
CLAUDE.md                  personalidad y reglas del editor
context/                   canal, estilo de edición, sonido, herramientas, decisiones
.claude/skills/            shorts-editor, hooks-library, reference-analysis, niche-research
templates/brief.md         plantilla de cada video
projects/<fecha-slug>/     un proyecto por video (crudos y renders fuera de git)
examples/<slug>/           análisis de Shorts de referencia
ideas/                     notas, referencias y backlog del dueño
assets/                    SFX, música, fuentes y overlays con licencia
docs/setup.md              instalación en Windows
```

## Fases

- [x] **1.** Base del repo
- [ ] **2.** Investigación de nicho y rebranding del canal
- [ ] **3.** Análisis de 10–15 Shorts virales → estilo de edición y biblioteca de ganchos
- [ ] **4.** Short piloto de principio a fin
- [ ] **5.** Línea de marketing para empresas (Lokma), aparte del canal
