# Un solo archivo, sin dependencias

- **Un solo archivo:** todo vive en `index.html`, con el CSS en el `<style>` del `<head>` y el JS en el `<script>` del final. No crees archivos `.css` ni `.js` aparte salvo que el usuario lo pida.
- **Nada externo:** no añadas frameworks, librerías, CDNs ni pasos de build.
  - La única dependencia externa permitida son las fuentes **Manrope e Inter de Google Fonts**, que el usuario aprobó para el estilo VILT.
  - Mantén siempre el respaldo `system-ui, sans-serif`, para que la página funcione sin conexión.
- **Iconos:** van como SVG dentro del propio archivo (ver el botón de YouTube), no como imágenes ni fuentes de iconos.
