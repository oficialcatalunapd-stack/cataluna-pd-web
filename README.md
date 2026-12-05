# Cataluña PD — Portal institucional

Web estática preparada para publicarse con **GitHub Pages**.

## Archivos
- `index.html`: estructura y contenido.
- `styles.css`: diseño adaptable a móvil, tablet y ordenador.
- `script.js`: menú móvil, año automático y navegación.
- `assets/logo.webp`: logotipo facilitado para Cataluña PD.

## Publicar con GitHub Pages
1. Crea un repositorio en GitHub, por ejemplo `cataluna-pd-web`.
2. Sube **todo el contenido** de esta carpeta al directorio raíz del repositorio. No subas únicamente el ZIP.
3. En GitHub, entra en **Settings → Pages**.
4. En **Build and deployment**, selecciona `Deploy from a branch`.
5. Selecciona la rama `main` y la carpeta `/ (root)`. Pulsa **Save**.
6. Espera a que GitHub Pages publique la web. La dirección aparecerá en esa misma sección.

## Personalización
- El enlace de Discord está en `index.html`, busca `https://discord.gg/6dtZFttt7k` y sustitúyelo si cambia.
- Las fotografías de fondo usan imágenes remotas de Unsplash. Si quieres control total, descarga fotografías autorizadas y cambia sus URL en `styles.css`.
- Edita los textos directamente en `index.html`.

## Nota
Cataluña PD se presenta como un proyecto de roleplay independiente. La web no afirma representar oficialmente a organismos públicos.


## Última actualización
- Portada con silueta gráfica de Cataluña.
- Tarjetas de los cuatro cuerpos y acceso directo al Discord `https://discord.gg/M4HPFqnKfQ`.
- Mensaje de incorporación: sin oposiciones, abrir ticket y solicitar placa.
- Pie con aviso de derechos reservados.
- La foto de Mossos facilitada se encuentra en `assets/mossos.jpg`.
- La foto de Guàrdia Urbana facilitada se encuentra en `assets/gub.jpg`.
- Para añadir las otras tres fotos, guárdalas como `assets/gub.jpg`, `assets/sem.jpg` y `assets/bombers.jpg`, y cambia los bloques `photo-placeholder` correspondientes por etiquetas `<img>` en `index.html`.

- Portada actualizada: se elimina el contorno amarillo de Cataluña y se coloca el logotipo de Cataluña PD dentro de un emblema circular.
