# Verificación de cambios

- Comprueba los cambios visibles en el navegador, sirviendo la página con `python -m http.server 8765` (la configuración `web` de `.claude/launch.json`). Ábrela en `http://localhost:8765/index.html`; no uses `file://` ni URLs `data:`, porque ahí localStorage falla.
- **Si tocas la lista de tareas, prueba:**
  - añadir una tarea;
  - marcarla como hecha;
  - filtrar;
  - borrarla;
  - recargar la página y ver que todo sigue igual.
- **Después:** borra las tareas de prueba de localStorage para no dejar datos falsos en el navegador del usuario.
