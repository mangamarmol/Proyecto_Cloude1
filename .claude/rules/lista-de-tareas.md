---
paths:
  - "index.html"
---

# Lista de tareas (JS)

- **Persistencia:**
  - usa solo localStorage, con la clave `'mis-tareas'`;
  - cada tarea es un objeto `{id, text, done}`;
  - si cambias esa forma, el código debe seguir cargando sin errores las tareas que ya estaban guardadas con la forma antigua.
- **localStorage:** todo acceso va dentro de try/catch, a través de `load()` y `save()`. La página tiene que funcionar aunque el almacenamiento esté bloqueado.
- **Flujo de cada cambio:** modificar `tasks`, luego `save()` y luego `render()`. No toques el DOM de la lista fuera de `render()`.
- **Seguridad:** el texto que escribe el usuario se inserta con `textContent`, nunca con `innerHTML`.
- **Accesibilidad:**
  - los botones solo con icono llevan `aria-label`;
  - los filtros usan `aria-pressed`;
  - el contador mantiene `aria-live`.
- **Textos de la interfaz:** en español. Cuida el singular y el plural, como en «1 pendiente» frente a «2 pendientes».
