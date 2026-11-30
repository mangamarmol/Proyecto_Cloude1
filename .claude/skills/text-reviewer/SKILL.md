---
name: text-reviewer
description: Revisa los textos visibles de la web personal (index.html) en busca de faltas de ortografía, tono poco cercano y anglicismos, y propone correcciones. Úsala cuando el usuario pida revisar, corregir o pulir los textos, la redacción o la ortografía de la página.
---

# Revisor de textos de la web

Revisa los textos en español de `index.html` y propón correcciones en tres aspectos: ortografía, tono cercano y anglicismos.

## Qué textos revisar

Revisa todo lo que lee una persona que visita la página:

- el contenido de las etiquetas HTML: títulos, párrafos, botones, enlaces, etiquetas y footer;
- los atributos `placeholder`, `aria-label` y `title`, y el `<title>` del documento;
- las cadenas de texto del `<script>` que se muestran en pantalla, como los mensajes de lista vacía, el contador de pendientes o el texto de los `aria-label` que se generan.

No revises nombres de clases, IDs, claves de localStorage, comentarios del código ni URLs.

## Criterios

### 1. Ortografía y gramática

- Tildes, incluidas las diacríticas (tú/tu, mí/mi, más/mas, aún/aun, qué/que en preguntas).
- Signos de apertura: `¿` y `¡`.
- Concordancia y plurales, también en los textos que genera el JS («1 pendiente» frente a «2 pendientes»).
- Mayúsculas: en español, los títulos solo llevan mayúscula inicial («Sobre mí», no «Sobre Mí»).
- Puntuación, espacios dobles y comillas. Usa comillas latinas « » en el texto.

### 2. Tono cercano

- Trata al visitante de **tú**, de forma coherente en toda la página. No mezcles tú y usted.
- Prefiere frases cortas, directas y en voz activa.
- Evita las fórmulas corporativas o impersonales («se ofrece», «soluciones integrales», «sinergias»). En la parte personal, habla en primera persona («Trabajo en…», «Me gusta…»).
- Cercano no significa vulgar: nada de jerga ni emojis, salvo que el usuario los quiera.

### 3. Anglicismos

Señala los anglicismos que tengan una alternativa natural en español. Por ejemplo:

| Anglicismo | Alternativa |
|---|---|
| email, mail | correo, correo electrónico |
| feedback | opinión, comentarios |
| skills | habilidades |
| background | trayectoria, formación |
| freelance | autónomo, por cuenta propia |
| link | enlace |
| post | publicación, artículo |
| online | en línea, en internet |
| hobby | afición |
| team | equipo |
| deadline | fecha límite, plazo |
| to-do, todo list | lista de tareas |

**No los señales cuando:**
- son **nombres propios o marcas** (YouTube, LinkedIn, GitHub);
- son términos técnicos sin alternativa asentada (por ejemplo, «software»), aunque en ese caso puedes comentarlo;
- son calcos ya aceptados por la RAE que suenan naturales.

Fíjate también en los calcos sintácticos, como «en base a» (mejor «a partir de» o «según») o «aplicar a un puesto» (mejor «solicitar un puesto»).

## Textos de ejemplo

Muchos textos de la página son todavía de ejemplo: «Tu profesión aquí», «Habilidad 1», «Proyecto uno», «tu@email.com», «@tu-canal». Revísalos igual, pero indica que son de ejemplo. **No los sustituyas por datos inventados.** Si el usuario quiere cambiarlos, pídele la información real.

## Cómo informar

1. Muestra una tabla con estas columnas: **Sección** (por ejemplo, Cabecera, Sobre mí, Tareas o Contacto), **Texto actual**, **Propuesta**, **Motivo** (ortografía, tono o anglicismo).
2. Ordena las filas por la posición del texto en la página.
3. Si no encuentras nada en algún criterio, dilo en una línea.
4. **No edites el archivo hasta que el usuario confirme.** Cuando confirme:
   - aplica solo los cambios que haya aprobado;
   - si un texto aparece en varios sitios (por ejemplo, el email o el canal en la cabecera y en Contacto), cámbialo en todos;
   - respeta las reglas de `.claude/rules/`.
