# Estímulos Reactivos · Rehabilitación

PWA minimalista para ejercicios de alcance, equilibrio, apoyo monopodal y agilidad.
Muestra un número (1–4) gigante sobre fondo rojo o azul según la mano asignada, con pitidos al cambiar de estímulo.

## Publicar en GitHub Pages
1. Crea un repositorio nuevo en GitHub (por ejemplo `estimulos-rehab`).
2. Sube **todo el contenido de esta carpeta** a la raíz del repositorio (incluido `.nojekyll`).
3. En el repositorio: **Settings → Pages → Build and deployment**: *Source* = `Deploy from a branch`, *Branch* = `main` y carpeta `/ (root)`. Guarda.
4. En 1–2 minutos estará en `https://TU-USUARIO.github.io/estimulos-rehab/`.

## Instalar en móvil o tablet
- **Android / Chrome:** menú ⋮ → *Instalar aplicación*.
- **iPhone / iPad / Safari:** Compartir → *Añadir a pantalla de inicio*.

Una vez abierta una vez con conexión, funciona sin internet.

## Actualizar
Tras cambiar `index.html`, cambia el número de versión de `CACHE` en `sw.js` (por ejemplo `estimulos-v2`) para que los dispositivos descarguen la nueva versión.

## Archivos
- `index.html`: la app completa (HTML, CSS y JS).
- `manifest.webmanifest`: nombre, iconos y modo pantalla completa.
- `sw.js`: service worker (uso sin conexión).
- `*.png`, `favicon.ico`: iconos (todos en la raíz, sin carpetas).
