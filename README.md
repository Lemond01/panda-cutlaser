# Panda Cut Laser · Página Próximamente

Página temporal para el dominio de Panda Cut Laser mientras se programa el sitio completo. Es una sola página estática: no tiene cookies, analítica ni formularios.

## Archivos

- `index.html`: la página completa, con el estilo dentro del mismo archivo.
- `assets/panda.webp`: el panda constructor, con fondo transparente.
- `assets/logo.png`: el logo de Panda Cut Laser.
- `assets/favicon.png`: el ícono de la pestaña.
- `.nojekyll`: hace que GitHub Pages publique los archivos tal cual.

## Publicar en GitHub Pages

1. Sube todos los archivos a la raíz del repositorio (rama `main`).
2. En el repositorio entra a **Settings → Pages**.
3. En **Build and deployment**, elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
4. En uno o dos minutos la página queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Antes de pasarla al dominio de la clienta

- Quita la línea `<meta name="robots" content="noindex">` para que Google sí la muestre.
- Pon la dirección real de Instagram en el `data-url=""` de su botón (al final de `index.html`, marcado con TODO). Mientras esté vacío, el botón no hace nada.
- Confirma el horario y el número de WhatsApp (444 706 0575).
