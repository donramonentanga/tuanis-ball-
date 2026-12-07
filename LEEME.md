# Rompe Ladrillos: cómo instalarlo en el celular sin tiendas

Esta carpeta es una aplicación web instalable (PWA). Se sube una vez a internet y después cada persona la instala desde el navegador. No hace falta App Store, Google Play, Mac ni pagar nada.

## Archivos

- `index.html`: el juego.
- `manifest.json`: nombre, colores e íconos de la app.
- `sw.js`: hace que el juego funcione sin internet después de la primera vez.
- `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`: íconos.

Los archivos deben quedar juntos en la misma carpeta y con estos nombres exactos.

## Paso 1. Publicarlo gratis con GitHub Pages

1. Crea una cuenta gratuita en https://github.com (si ya tienes una, inicia sesión).
2. Arriba a la derecha toca **+** y luego **New repository**.
3. Ponle un nombre, por ejemplo `rompe-ladrillos`. Déjalo como **Public** y toca **Create repository**.
4. En la página del repositorio toca el enlace **uploading an existing file**.
5. Arrastra todos los archivos de esta carpeta (no la carpeta, sino los archivos de adentro) y toca **Commit changes**.
6. Entra a **Settings** y, en el menú de la izquierda, a **Pages**.
7. En **Source** elige **Deploy from a branch**, en **Branch** elige **main** y la carpeta **/ (root)**, y toca **Save**.
8. Espera uno o dos minutos y recarga la página. Arriba aparecerá la dirección del juego, parecida a:
   `https://TU-USUARIO.github.io/rompe-ladrillos/`

Esa dirección es la que vas a abrir en los teléfonos. Ya usa https, que es obligatorio para poder instalarla.

## Paso 2. Instalarlo en Android

1. Abre la dirección en **Chrome**.
2. Toca el menú **⋮** (arriba a la derecha).
3. Toca **Instalar aplicación** o **Agregar a la pantalla principal**.
4. Confirma. El ícono aparecerá junto a tus otras apps.

## Paso 3. Instalarlo en iPhone o iPad

1. Abre la dirección en **Safari** (en iPhone tiene que ser Safari).
2. Toca el botón **Compartir** (el cuadrado con una flecha hacia arriba).
3. Baja y toca **Agregar a pantalla de inicio**.
4. Toca **Agregar**.

## Cómo se juega en el celular

Desliza el dedo sobre la pantalla del juego para mover la pala y toca para lanzar la bola. Se juega mejor con el teléfono en horizontal.

## Si cambias el juego después

1. Sube el archivo modificado a GitHub de la misma forma (reemplaza el anterior).
2. En `sw.js` cambia `rompe-ladrillos-v1` por `rompe-ladrillos-v2` (y así cada vez) y súbelo también.
3. En el teléfono, abre la app dos veces para que tome la versión nueva.
