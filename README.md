# junta-glp1-oral

Sitios de apoyo de la junta consultiva del 4 de diciembre de 2026 (Bogotá), convocada por la Asociación Colombiana de Endocrinología, Diabetes y Metabolismo. Diseño, moderación y análisis: Festina Lente.

- `index.html`: sitio de panelistas. Las tres tareas (formulario previo, votación y formulario de cierre), la agenda, cómo se vota y las reglas de la sesión.
- `tablero-4d12/index.html`: pantalla de sala, para proyectar. Agenda con el bloque en curso, acceso a las diapositivas de cada bloque, códigos QR de los formularios, pantalla de votación y recursos. No se enlaza desde el sitio de panelistas.
- `tablero-4d12/guion/index.html`: guion del moderador, que no se proyecta. Reglas, repregunta de cada bloque y fuentes de las cifras.

Sitios estáticos, de un solo archivo cada uno, sin dependencias de construcción. Llevan `noindex` y `robots.txt` cierra el rastreo. No guardan ni envían datos: los formularios están en Kobo.

## Publicación

GitHub Pages desde la rama `main`, carpeta raíz (Settings > Pages > Deploy from a branch).

- Panelistas: `https://festinalente-cc.github.io/junta-glp1-oral/`
- Pantalla de sala: `https://festinalente-cc.github.io/junta-glp1-oral/tablero-4d12/`
- Guion del moderador: `https://festinalente-cc.github.io/junta-glp1-oral/tablero-4d12/guion/`

## Enlaces de los formularios

El sitio de panelistas y la pantalla de sala tienen al inicio de su `<script>` un bloque `ENLACES` con las direcciones vacías: formularios de Kobo, presentación (un PDF; cada bloque abre su diapositiva con `#page=N`) y carpeta de la evidencia. Mientras estén vacías, los botones aparecen desactivados. Para activarlos, pegue cada dirección y publique.

El contenido es el aprobado en el paquete documental, versión 2. Cualquier cambio de texto pasa primero por la aprobación del patrocinador.
