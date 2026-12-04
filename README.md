# Portfolio — Rubén Gili Ramírez

Portfolio personal publicado en **[rubengiliramirez.github.io](https://rubengiliramirez.github.io/)**. Diseño limpio en blanco y negro con la tipografía Syne, transiciones cortas por sección y versión en español e inglés. Sin frameworks, sin dependencias y sin paso de build.

## Estructura

```
index.html        Página única: HTML, CSS y JavaScript
img/              Logo, capturas de los proyectos (WebP), iconos e imagen para redes
fonts/            Syne (variable, 400–800), alojada en el propio sitio
```

## Decisiones técnicas

**HTML, CSS y JavaScript sin framework.** Es contenido estático de cinco secciones; un framework añadiría peso y un paso de compilación sin aportar nada.

**Diseño en dos columnas.** En escritorio, la columna izquierda (nombre, rol, navegación y enlaces de contacto) queda fija mientras se recorre el contenido. En móvil pasa a una sola columna con los títulos de sección fijos al hacer scroll.

**Paleta en blanco y negro.** Colores definidos como variables en `:root`. Las capturas de los proyectos se muestran en escala de grises y recuperan el color al pasar el ratón.

**Intro automática.** El logo se dibuja de izquierda a derecha con una barra de carga y la pantalla sube como un telón (unos 2 s). Se salta con un clic, una tecla, la rueda o el botón «Saltar intro», solo aparece una vez por pestaña (`sessionStorage`) y no aparece si se entra con un enlace a una sección o con «reducir movimiento».

**Transición por sección.** Cada sección aparece con un fundido y un desplazamiento de 16 px escalonado (0,6 s) y la línea de su título se dibuja al entrar en pantalla. Lo detecta `IntersectionObserver`, que también marca la sección activa en el menú.

**Foco que sigue al ratón.** Un degradado radial muy suave sigue al puntero en escritorio, actualizado con `requestAnimationFrame`. No se activa en pantallas táctiles ni con «reducir movimiento».

**Bilingüe con un diccionario propio.** Atributos `data-i18n`, `data-i18n-html`, `data-i18n-aria` y `data-i18n-alt`; el idioma se recuerda con `localStorage`.

**Accesibilidad.** Enlace para saltar al contenido, estructura con encabezados reales, iconos con nombre accesible, foco visible y botones y enlaces de al menos 44 px. Auditado con axe-core sin incidencias.

## Ejecutar en local

```bash
python -m http.server 8000
# y abre http://localhost:8000
```
