# Instalación en el portátil (Windows)

Una sola vez. Al terminar, abre la carpeta del repo en VS Code con Claude Code y pídele: "verifica el setup".

## 1. Programas base

| Programa | Para qué | Cómo |
|---|---|---|
| Git | Clonar y guardar el repo | https://git-scm.com/download/win |
| Node.js 22.19 o más nuevo (LTS) | HyperFrames | https://nodejs.org |
| Python 3.10 o más nuevo | rea-video | https://www.python.org/downloads/ (marcar "Add to PATH") |
| FFmpeg | Cortar, convertir y renderizar video | En PowerShell: `winget install Gyan.FFmpeg` |
| yt-dlp | Bajar referencias para analizarlas | `winget install yt-dlp.yt-dlp` |
| VS Code + extensión Claude Code | Trabajar con el editor | https://code.visualstudio.com |

Comprueba en una terminal nueva:
```bash
git --version
```
```bash
node --version
```
```bash
python --version
```
```bash
ffmpeg -version
```

## 2. Clonar el repo
```bash
git clone https://github.com/Latticee363/edit-videos.git
```

## 3. Skills de HyperFrames (edición y render)

Dentro de la carpeta del repo:
```bash
npx skills add heygen-com/hyperframes
```
En el menú elige **Core Skills**. La primera vez que se use, HyperFrames pide permiso para enviar una nota de uso: puedes decir que no.

Opcional y gratis: crear cuenta en HeyGen y hacer `npx hyperframes auth login` para acceder al catálogo de música y a 3 min/mes de voz.

## 4. rea-video (análisis de referencias)
```bash
claude plugin marketplace add JuneYaooo/rea-video
```
```bash
claude plugin install rea-video@rea-video
```
La primera vez que se use, Claude instala su CLI (necesita Python 3.10+ y FFmpeg). Si hay varias versiones de Python, usar `py -3.12 -m pip ...`.

## 5. Clave gratis de Gemini (opcional, recomendada)

Sirve para la voz Gemini TTS y para la visión de rea-video. Es **distinta** de tu suscripción Gemini Pro.
1. Créala en https://aistudio.google.com/app/apikey
2. Guárdala en un archivo `.env` en la raíz del repo (está en `.gitignore`, **nunca se sube**):
```
GEMINI_API_KEY=tu_clave
```

## 6. Disco

Con ~47 GB libres: los crudos van en Google Drive (con "Google Drive para escritorio" puedes tenerlos como carpeta) y los renders se borran cuando el video ya está publicado.
