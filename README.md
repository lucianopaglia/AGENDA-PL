# Agenda PL Studios

Agenda de eventos de PL Studios: calendario por mes, montos en USD y UYU, pagos parciales, restante a cobrar y seguimiento de entrega del material.

Es un único archivo, `index.html`, sin dependencias de build. Las tipografías (Archivo, IBM Plex Mono) se cargan desde Google Fonts.

## Importante: dónde se guardan los datos

Esta agenda nació como artefacto de Claude y guarda los eventos en la base de datos de artefactos de claude.ai (`window.claude.use("db")`).

- Los eventos, pagos y entregas **no están en este repo**. Siguen en la cuenta de Claude.
- Abierta fuera de claude.ai (por ejemplo desde GitHub Pages o un archivo local), la página no puede leer ni guardar eventos y muestra el aviso "Abrila desde claude.ai".

Este repo sirve como respaldo y control de versiones del código. Para usarla de forma independiente hay que reemplazar el bloque `// ---------- data ----------` del script por otro almacenamiento (Supabase, Firebase, etc.).

## Estructura

- `index.html`: la app completa (HTML, CSS y JS).
