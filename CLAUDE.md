# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es

Página web personal de Manuel Mármol en **un único archivo**, `index.html`, con el CSS y el JS en línea. No hay build, dependencias, linter ni tests. Comunícate con el usuario en español.

## Ejecutar en local

```powershell
python -m http.server 8765
```

Luego abre `http://localhost:8765/index.html`. `.claude/launch.json` define esto como la configuración `web` del panel de previsualización.

Hay que servir la página por HTTP: con `file://` o con URLs `data:`, localStorage puede estar bloqueado y la lista de tareas no guarda nada.

## Estructura de `index.html`

- **Tema**: estilo VILT en su variante clara (skill `apariencia-vilt`; detalles en `.claude/rules/estilo.md`).
  - Los colores son variables CSS en `:root` (`--magenta`, `--ink`, `--night`, `--bg`…).
  - Las fuentes son Manrope e Inter, cargadas desde Google Fonts con respaldo del sistema.
  - Todas las esquinas son rectas.
- **Secciones**:
  - barra superior fija (`.topbar`) con la marca, el menú en minúsculas y el botón de YouTube;
  - portada (`header.hero`) con el nombre y la profesión en un bloque resaltado (`.highlight`);
  - `#sobre-mi`, `#proyectos` y `#tareas`;
  - `#contacto` como banda oscura;
  - el footer.

  Cada sección contiene su propio `.wrap`.
- **Lista de tareas** (el IIFE del final del archivo):
  - Guarda las tareas en localStorage, en la clave `'mis-tareas'`, como un array de `{id, text, done}`. Las nuevas se añaden al principio con `unshift`.
  - Todo el acceso a localStorage va dentro de try/catch en `load()` y `save()`; mantenlo así.
  - `render()` reconstruye la lista entera desde el estado `tasks` y el filtro activo (`all` / `active` / `done`, marcado con `aria-pressed`). También actualiza el contador de pendientes, el botón «Borrar completadas» y el mensaje de lista vacía. Cada cambio sigue el patrón: mutar `tasks` → `save()` → `render()`.
  - El texto de las tareas se inserta con `textContent`, nunca con `innerHTML`.

## Contenido pendiente

Gran parte del texto aún es de ejemplo y el usuario lo irá sustituyendo:
- la profesión, la tagline y «Sobre mí»;
- las habilidades y los proyectos;
- el email, LinkedIn y el canal de YouTube (`youtube.com/@tu-canal`, que aparece en la cabecera y en Contacto).

No inventes datos reales: pídeselos al usuario.
