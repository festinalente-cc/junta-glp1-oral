# junta-glp1-oral

Sitios de apoyo de la junta consultiva del 4 de diciembre de 2026 (Bogotá), convocada por la Asociación Colombiana de Endocrinología, Diabetes y Metabolismo. Diseño, moderación y análisis: Festina Lente.

- `index.html`: sitio de panelistas. Las tres tareas (formulario previo, votación y formulario de cierre), la agenda, cómo se vota y las reglas de la sesión.
- `tablero-4d12/index.html`: tablero del moderador. Guion por bloque, pantalla de votación y fuentes de las cifras. No se enlaza desde el sitio de panelistas.

Sitios estáticos, de un solo archivo cada uno, sin dependencias de construcción. Llevan `noindex` y `robots.txt` cierra el rastreo. No guardan ni envían datos: los formularios están en Kobo.

## Publicación

GitHub Pages desde la rama `main`, carpeta raíz (Settings > Pages > Deploy from a branch).

- Panelistas: `https://festinalente-cc.github.io/junta-glp1-oral/`
- Moderador: `https://festinalente-cc.github.io/junta-glp1-oral/tablero-4d12/`

## Enlaces de los formularios

Cada archivo tiene al inicio de su `<script>` un bloque `ENLACES` con las direcciones de Kobo vacías. Mientras estén vacías, los botones aparecen desactivados. Para activarlos, pegue la dirección de cada formulario y publique.

El contenido es el aprobado en el paquete documental, versión 2. Cualquier cambio de texto pasa primero por la aprobación del patrocinador.
