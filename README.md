# Portfolio — Rubén Gili Ramírez

Portfolio personal publicado en **[rubengiliramirez.github.io](https://rubengiliramirez.github.io/)**. Diseño oscuro (fondo negro y texto blanco) con la tipografía Syne, animaciones al hacer scroll y versión en español e inglés. Sin frameworks, sin dependencias y sin paso de build.

## Estructura

```
index.html        Página única: HTML, CSS y JavaScript
img/              Logo, capturas de los proyectos (WebP), iconos e imagen para redes
fonts/            Syne (variable, 400–800), alojada en el propio sitio
```

## Decisiones técnicas

**HTML, CSS y JavaScript sin framework.** Es contenido estático de cinco secciones; un framework añadiría peso y un paso de compilación sin aportar nada.

**Diseño en dos columnas.** En escritorio, la columna izquierda (nombre, rol, navegación e iconos de GitHub, LinkedIn y correo) queda fija mientras se recorre el contenido. En móvil pasa a una sola columna con los títulos de sección fijos al hacer scroll.

**Paleta en blanco y negro sobre fondo oscuro.** Colores definidos como variables en `:root`. Las capturas de los proyectos se muestran en escala de grises y recuperan el color al pasar el ratón.

**Intro automática.** El logo aparece en el centro y sale lanzado hacia la izquierda mientras la pantalla se desliza y la web entra desde la derecha (algo más de 1,5 s). Se salta con un clic, una tecla, la rueda o el botón «Saltar intro», solo aparece una vez por pestaña (`sessionStorage`) y no aparece si se entra con un enlace a una sección o con «reducir movimiento».

**Contenido por apartados (escritorio).** La página no hace scroll: cada apartado ocupa la columna derecha y la rueda, las flechas del teclado o el menú pasan al siguiente con una transición corta (fundido y desplazamiento de 48 px). No hay barra de scroll. Cada gesto de rueda o touchpad cuenta como un solo paso, aunque traiga inercia: si un apartado es más alto que la pantalla, el primer paso baja hasta su final y el siguiente cambia de apartado. Al volver atrás se entra por el final del apartado anterior. En móvil y tablet la página se desplaza de forma normal.

**Animaciones al hacer scroll.** El nombre aparece letra a letra; los párrafos, palabra a palabra desde una máscara; los proyectos y bloques suben con un fundido; las capturas se destapan de izquierda a derecha; las etiquetas aparecen una a una, y la línea de cada título se dibuja. Todo lo dispara `IntersectionObserver` una sola vez por elemento y solo se animan `transform`, `opacity` y `clip-path`.

**Foco que sigue al ratón.** Un degradado radial muy suave sigue al puntero en escritorio, actualizado con `requestAnimationFrame`. No se activa en pantallas táctiles ni con «reducir movimiento».

**Bilingüe con un diccionario propio.** Atributos `data-i18n`, `data-i18n-html`, `data-i18n-aria` y `data-i18n-alt`; el idioma se recuerda con `localStorage`.

**Accesibilidad.** Enlace para saltar al contenido, estructura con encabezados reales, iconos con nombre accesible, foco visible y botones y enlaces de al menos 44 px. Auditado con axe-core sin incidencias.

## Ejecutar en local

```bash
python -m http.server 8000
# y abre http://localhost:8000
```
