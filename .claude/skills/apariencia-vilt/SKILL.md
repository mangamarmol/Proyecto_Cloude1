---
name: apariencia-vilt
description: Guía visual para que páginas web, componentes o interfaces personalizadas se parezcan a la web corporativa de VILT (https://www.vilt-group.com/es/). Incluye colores, tipografías, botones, cabecera, pie y tono. Úsala cuando el usuario pida dar a un desarrollo «estilo VILT», «apariencia VILT», «look corporativo de VILT» o parecido. SIEMPRE pide confirmación al usuario antes de aplicarla.
---

# Apariencia VILT

Sistema visual extraído de https://www.vilt-group.com/es/ (revisado el 27/11/2026).

## 0. Pregunta antes de aplicar (obligatorio)

**No cambies ningún archivo con este estilo sin confirmación explícita del usuario.** Antes de editar:

1. **Explica en 2–3 líneas qué vas a cambiar:**
   - la paleta;
   - las tipografías Manrope e Inter;
   - los botones rectos;
   - el resaltado del titular.
2. **Señala los conflictos con las reglas del proyecto** (`.claude/rules/`, `CLAUDE.md`). Ejemplos:
   - el proyecto exige tema siempre oscuro, y VILT es claro;
   - el proyecto prohíbe fuentes externas, y VILT usa Google Fonts.
3. **Pregunta con `AskUserQuestion`:**
   - si aplica el estilo;
   - si usa la variante clara (la de la web) o la oscura (sección 7);
   - si carga las fuentes de Google Fonts o usa fuentes del sistema.
4. **Si el usuario dice que no, no apliques nada.** Una confirmación vale para ese desarrollo concreto, no para los siguientes.

## 1. Paleta

```css
:root {
  /* Marca */
  --vilt-magenta: #E90062;   /* color principal: CTA, destacados, títulos de sección, chevron del logo */
  --vilt-aqua:    #50E3C2;   /* acento secundario: palabras destacadas sobre fondo oscuro */
  /* Neutros */
  --vilt-ink:     #2B2E3A;   /* texto principal, bordes de botón, resaltado del titular, fondo del footer */
  --vilt-night:   #10051B;   /* bandas oscuras de llamada a la acción */
  --vilt-bg:      #FAFAFA;   /* fondo de página */
  --vilt-white:   #FFFFFF;   /* cabecera, tarjetas, inputs */
  --vilt-gray-1:  #F8F8F8;   /* fondos sutiles */
  --vilt-gray-2:  #E8E8E8;   /* separadores */
  --vilt-gray-3:  #BDBDBD;   /* enlaces del footer */
  --vilt-muted:   #999999;   /* texto secundario, textos del footer */
  --vilt-input-border: rgba(142,142,142,.5);
}
```

**Reglas de uso:**
- **Fondo y texto:** fondo claro (`--vilt-bg`) y texto `--vilt-ink`. No uses negro puro.
- **Magenta:**
  - es el único color fuerte;
  - úsalo poco: CTA principal, títulos de sección, palabras clave en negrita dentro del texto (`<strong>` en magenta, peso 700);
  - no lo uses para fondos grandes.
- **Aqua:** solo para destacar una palabra sobre fondo oscuro. Por ejemplo, «¿Quieres ver nuestros **casos de éxito**?».
- **Contraste:**
  - texto blanco sobre `--vilt-ink`, `--vilt-night` o magenta;
  - texto ink sobre blanco o `--vilt-bg`.

## 2. Tipografía

- **Titulares:** **Manrope**, con pesos muy ligeros (200–300) en tamaños grandes y `letter-spacing` negativo (-1px).
- **Texto, menú y formularios:** **Inter**.
- **Carga desde Google Fonts** (solo si el usuario lo acepta; si no, usa `system-ui, sans-serif` como alternativa):
  ```html
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@100;300;400;700&family=Manrope:wght@200;300;400;800&display=swap" rel="stylesheet">
  ```

| Elemento | Fuente | Tamaño (escritorio) | Peso | Otros |
|---|---|---|---|---|
| Titular principal (hero) | Manrope | `clamp(2.8rem, 7vw, 6.25rem)` (100px) | 200 | line-height 1.2, letter-spacing -1px |
| Título destacado de bloque | Manrope | `clamp(2.5rem, 5vw, 5rem)` (80px) | 800 | line-height .9, letter-spacing -0.05em |
| Título de sección | Manrope | `clamp(1.8rem, 3.5vw, 2.8rem)` (45px) | 300 | color magenta, letter-spacing -1px |
| Antetítulo / etiqueta | Manrope | ~29px | 300 | MAYÚSCULAS, letter-spacing 2px, magenta |
| Párrafo destacado | Inter | 20px | 300 | line-height 1.8, letter-spacing 1px |
| Texto base | Inter | 16px | 400 | line-height 1.5 |
| Texto pequeño / footer | Inter | 14px (legal 12px) | 300–400 | color `--vilt-muted` |
| Menú | Inter | 16px | 400 | **todo en minúsculas** (`text-transform: lowercase`) |

**Detalle característico: el resaltado del titular.** Una parte del titular va en un bloque sólido `--vilt-ink`, con texto blanco y peso 400, mientras el resto sigue en peso 200:

```html
<h1 class="hero">El futuro no tiene límites<br><b class="highlight">replantea tu negocio</b><br>en la era de la IA.</h1>
```
```css
.highlight { background: var(--vilt-ink); color: #fff; font-weight: 400; padding: 0 .32em; box-decoration-break: clone; -webkit-box-decoration-break: clone; }
```

## 3. Botones y formularios

- **Esquinas rectas:** `border-radius: 0` en todo (botones, tarjetas, inputs). **Nada de pastillas ni esquinas redondeadas.**
- **Botón principal (CTA):**
  - estilo: fondo magenta, texto blanco, Manrope 400, MAYÚSCULAS;
  - medidas: letter-spacing 3px, padding `10px 14px`, tamaño 16–21px;
  - ejemplos: «CONECTA AHORA», «SUSCRÍBETE».
- **Botón secundario:**
  - estilo: fondo blanco, borde de **4px** sólido `--vilt-ink`, texto ink, Manrope 400, MAYÚSCULAS;
  - medidas: letter-spacing 2px, padding `10px 24px`;
  - suele llevar una flecha `→` delante («→ MÁS INFORMACIÓN»).
- **Botón fantasma sobre fondo oscuro:** borde de 1px blanco, texto blanco en Inter 16px y una flecha `→` detrás.
- **Inputs:**
  - estilo: fondo blanco, borde de 1px `--vilt-input-border`, sin radio;
  - medidas: Inter 13–14px, alto de unos 44px.
- **Hover:** transición suave (`transition: all .2s`). En el CTA, oscurece un poco el magenta. En los botones de borde, invierte los colores (el fondo pasa a ink y el texto a blanco).

```css
.btn { font-family: Manrope, sans-serif; text-transform: uppercase; border-radius: 0; cursor: pointer; transition: all .2s; text-decoration: none; display: inline-flex; align-items: center; gap: .6em; }
.btn--primary { background: var(--vilt-magenta); color: #fff; border: 1px solid var(--vilt-magenta); letter-spacing: 3px; padding: 10px 14px; }
.btn--primary:hover { background: #c40052; border-color: #c40052; }
.btn--outline { background: #fff; color: var(--vilt-ink); border: 4px solid var(--vilt-ink); letter-spacing: 2px; padding: 10px 24px; }
.btn--outline:hover { background: var(--vilt-ink); color: #fff; }
```

## 4. Estructura y maquetación

- **Cabecera:**
  - fija arriba, fondo blanco;
  - logo a la izquierda y menú en minúsculas repartido a lo ancho (Inter 16px, color ink, padding `15px 10px`);
  - selector de idioma a la derecha («español ⌄»);
  - sin sombra; como mucho, una línea `--vilt-gray-2` al hacer scroll.
- **Hero:**
  - fondo `--vilt-bg` y mucho aire;
  - titular enorme y ligero con el bloque resaltado;
  - botón secundario «→ MÁS INFORMACIÓN» alineado arriba a la derecha.
- **Contenedor:** ancho máximo de 1600px con 40px de padding lateral. En páginas de texto, conviene limitar la lectura a 2 columnas o a unos 70ch.
- **Breakpoints:** 640px (s), 960px (m), 1200px (l) y 1600px (xl).
- **Secciones:**
  - padding vertical generoso (70px o más);
  - textos largos en **dos columnas** en escritorio y una en móvil.
- **Mosaico de tarjetas:**
  - imágenes a sangre con un velo de color pastel (rosa, aqua, gris, lila);
  - título en blanco y MAYÚSCULAS, Manrope en peso grueso;
  - sin separación ni bordes redondeados.
- **Banda de llamada a la acción:** fondo `--vilt-night`, texto blanco centrado, una palabra en aqua y un enlace ligero debajo (Inter 100, «¿Hablamos?»).
- **Footer:**
  - fondo `--vilt-ink` y padding de 70px;
  - texto `--vilt-muted` a 14px;
  - enlaces legales `--vilt-gray-3` en Inter 300 14px, en fila;
  - a la derecha, bloque de newsletter: título en negrita y botón magenta a lo ancho con «SUSCRÍBETE →».
  - el borde superior del footer puede tener un recorte escalonado o geométrico.
- **Logo:**
  - es la palabra «VILT» en ink, letras espaciadas, con un **chevron `›` magenta** arriba a la derecha;
  - no lo enlaces desde vilt-group.com: pide al usuario el archivo SVG oficial;
  - si no lo hay, usa solo el nombre en texto: `VILT` más un `›` en magenta.

## 5. Iconos, imágenes y movimiento

- **Iconos:** de línea fina, monocromos (ink o blanco) y pequeños (16–20px). Las flechas `→` y `›` son un recurso recurrente.
- **Imágenes:** fotografía con un velo de color o en tonos suaves. Nada de ilustraciones caricaturescas.
- **Animaciones:** discretas (fundidos y desplazamientos cortos). Desactívalas siempre con `prefers-reduced-motion: reduce`.

## 6. Tono de los textos

- Hablan directamente al lector, de tú: «replantea tu negocio», «¿Te unes a nuestra comunidad?», «¿Hablamos?».
- Frases cortas y seguras. Mucha pregunta retórica como llamada a la acción.
- Temas habituales: experiencia de cliente (CX), experiencia de empleado (EX), Total Experience (TX), IA.
- La web usa algunos términos en inglés de la industria (Customer Experience, newsletter). En proyectos con la skill `text-reviewer`, prioriza sus criterios sobre anglicismos.

## 7. Variante oscura (si el proyecto la exige)

Mantiene la identidad cambiando solo las superficies:

```css
:root {
  color-scheme: dark;
  --vilt-bg: #10051B;      /* fondo de página */
  --surface: #2B2E3A;      /* cabecera, tarjetas, inputs */
  --text: #FFFFFF;
  --muted: #BDBDBD;
  --border: #3A3E4D;
  /* --vilt-magenta y --vilt-aqua no cambian */
}
```

**Cambios respecto a la versión clara:**
- **Resaltado del titular:** pasa a fondo magenta con texto blanco.
- **Botón secundario:** borde blanco de 4px, texto blanco y fondo transparente.

## 8. Lista de comprobación al terminar

- [ ] Se pidió confirmación antes de aplicar el estilo.
- [ ] No queda ningún `border-radius` mayor que 0.
- [ ] El magenta solo aparece en CTA, títulos de sección y palabras clave.
- [ ] Los titulares van en Manrope ligera y el texto en Inter, o en las fuentes alternativas acordadas.
- [ ] El menú está en minúsculas y los botones en MAYÚSCULAS con espaciado entre letras.
- [ ] Los contrastes son legibles y la página funciona en móvil (375px) sin scroll horizontal.
- [ ] Se comprobó en el navegador.
