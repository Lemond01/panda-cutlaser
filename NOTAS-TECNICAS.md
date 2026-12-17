# Notas técnicas

Notas para quien mantenga la página "Próximamente" de Panda Cut Laser. La presentación pública está en el [README](README.md).

Es una sola página estática: HTML y CSS en `index.html`, un poco de JavaScript al final del mismo archivo y nada más. No hay librerías, compilación ni dependencias, salvo las fuentes de Google Fonts (Bricolage Grotesque y Rethink Sans).

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | La página completa, con el estilo y el script dentro. |
| `assets/panda.webp` | El panda constructor, con fondo transparente (864 × 864). |
| `assets/logo.png` | Logo para fondo claro (encabezado). |
| `assets/logo-claro.png` | Logo para fondo oscuro (pie). |
| `assets/favicon.png` | Ícono de la pestaña. |
| `capturas/` | Capturas que usa el README. La página no las usa. |
| `.nojekyll` | Archivo vacío. Le dice a GitHub Pages que publique los archivos tal cual, sin pasarlos por Jekyll. |

## Publicar en GitHub Pages

1. Sube los cambios a la rama `main` del repositorio.
2. En el repositorio entra a **Settings → Pages**.
3. En **Build and deployment**, elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
4. En uno o dos minutos la página queda en `https://lemond01.github.io/panda-cutlaser/`.

## Pendientes antes de pasarla al dominio definitivo

- [ ] Quitar `<meta name="robots" content="noindex">` para que Google sí la muestre.
- [ ] Poner la dirección de Instagram en el `data-url=""` de su botón (en el pie, marcado con `TODO`). Mientras esté vacío, el botón no hace nada.
- [ ] Actualizar la dirección en `<meta name="description">`: todavía dice "Pedro Moreno 375-B, Centro" y en la página ya dice "Pedro Moreno 375B, Barrio de Santiago, 78049".
- [ ] Cambiar `og:image` a una URL absoluta (`https://dominio/assets/panda.webp`). Facebook y WhatsApp no muestran la imagen de vista previa si la ruta es relativa.
- [ ] Confirmar el horario y el número de WhatsApp (444 706 0575).

## Cómo está hecha

### Enlaces externos como `<button>`

WhatsApp, "Cómo llegar", Facebook e Instagram son `<button type="button" data-url="…">`, no `<a href>`. Así el navegador no muestra la dirección en la esquina inferior izquierda al pasar el mouse. Un solo listener de `click` al final de `index.html` abre `data-url` con `window.open(url, '_blank', 'noopener')`. Si `data-url` está vacío, no hace nada.

- Enter y Espacio funcionan solos, porque en un `<button>` el teclado también dispara `click`.
- Para agregar otro enlace, basta con un `<button type="button" data-url="https://…">`. No hay que tocar el JavaScript.
- El único `<a href>` que queda es el logo del encabezado, que apunta a la misma página.

### Línea de corte y punto láser

- La línea punteada y el punto viven en el mismo `<svg class="corte">` (viewBox de 600 × 600, círculo de radio 294).
- El punto está en (594, 300), sobre la línea, y gira con CSS alrededor del centro (300, 300) con `transform-box: view-box`. Como comparte el sistema de coordenadas del SVG, sigue exactamente la línea en cualquier tamaño.
- El "corte" es una máscara: un círculo con `pathLength="100"` cuyo `stroke-dashoffset` va de 100 a 0 y va revelando la línea punteada.
- El giro de -150° (para que el corte empiece y termine a las 10 del reloj) está dentro del SVG (`<g transform="rotate(-150 300 300)">`) y no en el CSS del `<svg>`. Si se gira el `<svg>` entero, sus esquinas se salen de la pantalla y aparece scroll horizontal.
- El SVG va antes de la `<img>` del panda en el HTML, para que el panda quede por encima de la línea donde se tocan.
- El tamaño del punto se ajusta por rango de pantalla con `--escala-punto`, porque el SVG se escala con el disco. Queda entre unos 14 y 24 px.

**Ciclo de 9 s:** el corte tarda 2.4 s con `cubic-bezier(0.23, 1, 0.32, 1)`, queda quieto 6 s y la línea se desvanece en 0.6 s antes de volver a empezar. Para cambiar la velocidad hay que ajustar juntos la duración (`9s`, que aparece en tres `animation`) y los porcentajes de los tres `@keyframes` (`cortar`, `girar` y `desvanecer`). `cortar` y `girar` deben usar el mismo porcentaje y la misma curva, o el punto deja de ir en la punta del corte.

Con `prefers-reduced-motion: reduce` no hay animación: la línea se ve completa y el punto queda fijo a las 10.

### Diseño fluido

- **Sin ancho máximo.** El margen lateral es `--margen: clamp(20px, 5.5vw, 140px)` y lo comparten el contenido y el pie.
- **Título:** `clamp(46px, 5.2vw, 104px)` en escritorio. "CONSTRUYENDO", la palabra más larga, mide unas 7.8 veces el tamaño de letra; con 5.2vw siempre cabe en la columna de texto. En celular es de 40 px y baja entre 320 y 380 px de ancho.
- **Párrafo:** de 17 a 22 px, con un ancho máximo de 34em.
- **Botones y datos:** de 17 a 20 px. Sus medidas van en `em`, así que todo crece parejo con la letra.
- **Disco:** `clamp(300px, 36vw, 820px)`. En pantallas de 1000 px de alto o más también se limita a `100vh - 400px`, para que el pie se vea sin scroll en monitores de 1080 px de alto.
- **Estructura:** el `body` es una columna con `min-height: 100dvh`. `.pagina` (encabezado y contenido) crece y el pie queda al final.

### Cortes de pantalla

| Ancho | Diseño |
|---|---|
| hasta 600 px | Celular: una columna, panda arriba, botones a todo lo ancho, pie apilado a la izquierda. |
| 600 – 900 px | Tablet vertical: una columna con el disco más grande y los botones en fila. |
| 900 px o menos, en horizontal y hasta 520 px de alto | Celular horizontal: texto y panda lado a lado. |
| más de 900 px | Escritorio: dos columnas. |

### Pie

Franja color tinta a todo lo ancho, fuera de `.pagina`, con el mismo grano del fondo pero en blanco y a ~6 %. Sobre ese fondo el foco con teclado es dorado (`#F2B33D`), porque el azul marino no se ve.

## Cómo probarla

Abre `index.html` en el navegador o, mejor, sírvela con cualquier servidor local. Revisa estos tamaños en las herramientas de desarrollo:

320×568, 360×740, 390×844, 414×896, 768×1024, 1024×768, 1280×800, 1440×900, 1996×1219, 2560×1440 y celular horizontal 844×390.

En cada uno conviene comprobar:

- que no haya scroll horizontal;
- que el punto láser quede sobre la línea punteada;
- que "CONSTRUYENDO" no se corte;
- que los botones no se encimen;
- que el pie se vea completo y ocupe todo el ancho.

Para ver la línea completa y el punto quieto, activa "reducir movimiento" en el sistema o emula `prefers-reduced-motion` en las herramientas de desarrollo.
