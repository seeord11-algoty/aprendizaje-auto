# Guía interactiva de autorregulación académica

Guía del equipo de Yulisa Muñoz Campo, Jhon Freeider Ordoñez Troyano y Jhoan Sebastian Ordoñez Campo para el curso Técnicas de Aprendizaje Autónomo (Ingeniería en Inteligencia Artificial y Ciencia de Datos, Universidad del Cauca).

Es un solo archivo, `index.html`, sin instalar nada. Solo usa la fuente Archivo de Google Fonts; sin internet se ve con la fuente del sistema.

Enlace publicado: https://seeord11-algoty.github.io/aprendizaje-auto/

## Cómo publicarla en GitHub Pages

1. Sube `index.html` a la raíz del repositorio, en la rama `main`. El archivo tiene que llamarse exactamente `index.html`, en minúscula.
2. En GitHub, abre el repositorio y entra a **Settings → Pages**.
3. En **Build and deployment**, en **Source**, elige **Deploy from a branch**.
4. En **Branch**, elige `main` y la carpeta `/ (root)`. Pulsa **Save**.
5. Espera uno o dos minutos y abre `https://<usuario>.github.io/<repositorio>/`. Si sale un error 404, recarga con Ctrl + F5 y revisa que el archivo se llame `index.html`.

Cada vez que se sube un cambio a `main`, la página se vuelve a publicar sola en uno o dos minutos.

## Para actualizarla desde la terminal

```bash
git add index.html
git commit -m "Describe el cambio"
git push
```

## Datos del equipo

Lo que se marca en la guía (horario, seguimiento, autoquiz, rúbrica y reflexiones) se guarda en el navegador de cada uno, con claves que empiezan por `guiaAR3_`. No se sube a GitHub.

Para juntar el avance en la reunión del domingo:

1. Cada integrante abre **Ajustes → Descargar mi avance (.json)**.
2. En el navegador donde se va a juntar todo, se usa **Ajustes → Cargar un avance** con cada archivo, en modo **Combinar**.
3. Si algo sale mal, el aviso de abajo tiene **Deshacer** durante unos segundos.

## Archivos

- `index.html`: la guía.
- `logo.svg`: logo de la guía en vector (hoja con margen naranja y cuatro franjas de las fases). `logo.png` (512 px) es la imagen que sale al compartir el enlace y `apple-touch-icon.png` (180 px) el ícono en celulares.
- `avatares/`: fotos del equipo que salen en los círculos de cada integrante (192 × 192 px). Las fotos en tamaño original están en `avatares/originales/`.
- `index-antes.html`: copia de la versión anterior a las mejoras del 6 de diciembre de 2026. Se puede borrar cuando el equipo revise la nueva.
- `index-antes-ia.html`: copia de antes de rehacer la pantalla «Uso crítico y responsable de la inteligencia artificial». También se puede borrar.
