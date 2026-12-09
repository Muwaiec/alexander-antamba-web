# Prompt de arranque · Editor vertical con Claude

**Cómo usarlo:** abre Claude Code (o Claude con acceso a una carpeta de tu computadora), dale acceso a la carpeta donde vas a editar, copia todo el bloque de abajo y pégalo como primer mensaje.

---

```
Quiero que me prepares todo para editar videos verticales (Reels, TikTok, Shorts) contigo.
Hazlo paso a paso, explícame en una línea qué haces en cada paso y pídeme permiso antes de instalar algo.

PASO 1 · Revisa mi sistema
Dime qué sistema operativo tengo y revisa si ya están instalados (con su versión):
- Node.js (18 o más nuevo)
- FFmpeg (ffmpeg -version)
- Python 3.11, 3.12 o 3.13 (rembg no funciona con 3.14)
- faster-whisper (pip)
- rembg (pip)
Muéstrame una tabla: programa | ¿instalado? | versión | qué falta.

PASO 2 · Instala lo que falte
- En Mac usa Homebrew (brew install ffmpeg node python@3.12). Si no tengo Homebrew, dime cómo instalarlo y espera.
- En Windows usa winget (winget install Gyan.FFmpeg, OpenJS.NodeJS.LTS, Python.Python.3.12).
- Para Python crea un entorno virtual en una carpeta "editor-env" dentro de mi carpeta de usuario e instala ahí:
  pip install faster-whisper "rembg[cpu,cli]"
- Instala las Agent Skills de Remotion:
  npx skills add remotion-dev/skills
Si algo falla, lee el error, prueba una solución y explícame qué pasó. No sigas al paso 3 hasta que todo esté en verde.

PASO 3 · Crea la carpeta de trabajo
Dentro de la carpeta que te di, crea:
  material/        (aquí pondré mis videos en bruto, B-roll, logo, tipografías y una subcarpeta sfx/)
  referencias/     (aquí pondré 3 a 5 videos ya editados con el estilo que quiero)
  resultados/      (aquí guardarás todo lo que generes)

PASO 4 · Instala la skill de estilo
Te pasé (o voy a pasarte) la carpeta "editor-vertical-muwai" con un archivo SKILL.md.
- Si estás en Claude Code: cópiala a ~/.claude/skills/editor-vertical-muwai/ (en Windows: %USERPROFILE%\.claude\skills\editor-vertical-muwai\).
- Si estás en la app de Claude: dime cómo subirla como skill desde la configuración.
Luego confirma que la ves en tu lista de skills.

PASO 5 · Prueba rápida
Cuando ponga videos en referencias/, analízalos con la skill y crea resultados/ficha-estilo.md con mi estilo (tipografías, subtítulos, transiciones, ritmo, audio, gancho y CTA). Muéstrame el resumen y espera mi visto bueno.

Al final dame una lista corta de lo que quedó instalado y de lo que yo tengo que hacer ahora.
```

---

## Después del arranque

Para cada video nuevo:
1. Pon el video en bruto en `material/`.
2. Escribe algo como: *"Edita el video que está en material/ con mi estilo. Dura máximo 60 s y el CTA es comenta EDITAR."*
3. Claude te mostrará un storyboard para aprobar, luego una vista previa, y al final deja el video en `resultados/`.

¿Prefieres que lo editemos nosotros? Escríbenos a MUWAI.
