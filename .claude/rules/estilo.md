---
paths:
  - "index.html"
---

# Estilo visual (estilo VILT, variante clara)

La página sigue la skill `apariencia-vilt` en su variante **clara**, aprobada por el usuario el 27/11/2026. Si tienes dudas sobre medidas o componentes, consulta `.claude/skills/apariencia-vilt/SKILL.md`.

- **Tema:** siempre claro. No añadas un tema oscuro ni media queries `prefers-color-scheme` salvo que el usuario lo pida.
- **Colores:**
  - usa las variables de `:root`: `--magenta`, `--magenta-dark`, `--aqua`, `--ink`, `--night`, `--bg`, `--surface`, `--gray-1..3`, `--muted` y `--input-border`;
  - los únicos colores fijos permitidos son los de marca de terceros, como el rojo del icono de YouTube.
- **Magenta:** con moderación. Solo en el CTA principal, los títulos de sección, el chevron `›` de la marca, los estados hover y activos, y las palabras clave.
- **Aqua:** solo sobre fondos oscuros, como la banda de Contacto.
- **Tipografías:** `--font-title` (Manrope) para titulares, marca, botones y etiquetas, y `--font-text` (Inter) para el resto. Los titulares grandes van en pesos ligeros (200–300) con `letter-spacing` negativo.
- **Formas:** **esquinas rectas**. Nada de `border-radius` ni pastillas.
- **Textos:**
  - el menú y los filtros en minúsculas;
  - los botones y las etiquetas en MAYÚSCULAS con espaciado entre letras.
- **Componentes que hay que mantener:**
  - barra superior blanca y fija;
  - portada con el nombre en Manrope 200 y el bloque resaltado (`.highlight`) para la profesión;
  - botón con borde de 4px (`.btn-outline`);
  - CTA magenta (`.btn-primary`);
  - banda de Contacto en `--night`;
  - pie en `--ink`.
- **Móvil:** la página tiene que verse bien a unos 375px, sin scroll horizontal. Por debajo de 720px, la barra superior deja de ser fija.
- **Animaciones:** cualquier animación nueva debe quedar desactivada dentro de `@media (prefers-reduced-motion: reduce)`.
