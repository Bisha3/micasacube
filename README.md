# Mi Casa CUBE

Web estática con la experiencia de construir y mejorar una vivienda prefabricada CUBE: decisiones, plazos, gastos, calefacción, fotovoltaica, domótica y vehículo eléctrico.

Sitio publicado: [https://micasacube.com](https://micasacube.com)

## Secciones

- [Nuestros inicios](https://micasacube.com/): búsqueda de vivienda, terreno, hipoteca, obra y gastos totales.
- [Calefacción](https://micasacube.com/calefaccion/): ACS y calefacción por bomba de aerotermia, termostato, válvulas y derivador de excedentes.
- [Fotovoltaica](https://micasacube.com/fotovoltaica/): instalación de autoconsumo con vertido cero, sin baterías, y compensación de excedentes.
- [Domótica](https://micasacube.com/domotica/): unificación de dispositivos con Domoticz, red MikroTik y automatizaciones.
- [Vehículo eléctrico](https://micasacube.com/ev/): historia de los vehículos eléctricos y su recarga. Sección en construcción.

## Estructura del repositorio

```text
.
├── index.html
├── styles.css
├── CNAME
├── images/
├── calefaccion/
├── fotovoltaica/
├── domotica/
└── ev/
```

Cada sección tiene su propio `index.html` y su carpeta `images/`. La cabecera y el menú son comunes a todas las páginas.

## Publicación

El sitio se sirve con GitHub Pages desde la rama principal. El dominio personalizado está definido en `CNAME`.

## Imágenes pendientes

Algunas fotos del contenido original no están en el repositorio y no se han sustituido por otras imágenes:

- `images/1.jpg` (plano de la vivienda, en la página de inicio)
- `fotovoltaica/images/photo_2020-07-14_20-49-55-1.jpg`
- `fotovoltaica/images/photo_2020-07-14_20-50-16-1.jpg`
- `fotovoltaica/images/photo_2020-07-14_20-50-43-1.jpg`
- `fotovoltaica/images/photo_2020-07-18_01-12-35.jpg`

Cuando existan los archivos originales, basta con colocarlos en esas rutas y volver a enlazarlos en el HTML.
