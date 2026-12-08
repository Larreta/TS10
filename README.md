# MateLab ESPOL · Tarea 10

Web estática en HTML, CSS y JavaScript. Incluye los 15 ejercicios de TS10.pdf, 33 apartados, 137 pasos, teoría previa, laboratorios SVG y 16 PDF. Funciona sin conexión y sin instalar dependencias para utilizarla.

## Publicar en GitHub Pages

1. Descomprime el paquete ZIP en tu computadora.
2. En el repositorio de GitHub, abre Add file > Upload files.
3. Arrastra TODO el contenido descomprimido, incluidos los archivos de la raíz y las carpetas assets, pdf y fuentes. No subas el ZIP como sustituto de esos archivos. El paquete tiene menos de 100 archivos.
4. Comprueba que index.html quede en la raíz de la carpeta publicada, no dentro de una carpeta adicional.
5. Confirma la carga con Commit changes en la rama que vayas a publicar.
6. En Settings > Pages, selecciona Deploy from a branch y elige esa misma rama y /(root). Guarda la configuración.
7. Abre la dirección que muestre GitHub Pages cuando termine la publicación.

Puedes abrir index.html directamente antes de subir los archivos. Si actualizas un sitio anterior, sustituye su contenido por el de esta tarea en la carpeta publicada. Para conservar ambas tareas, publica esta carpeta en una subcarpeta diferente y enlázala desde la página anterior.

## Qué contiene

- index.html: estructura de la página y menú.
- estilos.css: diseño adaptable, temas, controles y estilos de impresión.
- app.js: navegación, cuaderno acumulativo, botones y preferencias locales.
- laboratorio.js: geometría vectorial SVG, cámara 3D, superficies de revolución y puntos auxiliares.
- datos.js: enunciados, teoría, soluciones, justificaciones y datos de los gráficos.
- formulas.js: catálogo de ecuaciones SVG vectoriales compiladas con pdfLaTeX. Se agrupan en un archivo para evitar superar el límite de archivos de una carga de GitHub.
- assets/: 13 páginas escaneadas del libro suministrado; la página 221 completa el ejercicio 2 de la página 220.
- pdf/: un documento completo y 15 documentos individuales.
- fuentes/contenido.json: contenido editable y fórmulas LaTeX.
- fuentes/soluciones.tex y fuentes/diagramas.pdf: fuente LaTeX editable del documento completo y sus ilustraciones vectoriales. Para recompilar, ejecuta pdfLaTeX dos veces desde la carpeta fuentes, con una distribución TeX que incluya amsmath, amssymb, graphicx, xcolor, geometry, fancyhdr e hyperref.

## Ejercicios incluidos

| Capítulo | Página impresa | Ejercicio |
| --- | --- | --- |
| 8 | 220–221 | 2 |
| 8 | 274 | 25 |
| 8 | 277 | 45 |
| 8 | 256 | 4 |
| 8 | 282 | 67 |
| 8 | 288 | 92 |
| 10 | 418 | 4, 5, 8 y 9 |
| 10 | 386 | 1, literales a–g |
| 10 | 420 | 16 |
| 10 | 423 | 28, literales a–e |
| 11 | 534 | 3 |
| 11 | 535 | 7, literales a–d |

## Uso del laboratorio

Los botones Anterior y Siguiente de la solución y el laboratorio seleccionan el mismo paso. Avanzar añade contenido al cuaderno; retroceder conserva los pasos ya abiertos. Para volver a empezar un apartado utiliza Reiniciar.

Arrastra los gráficos 3D o usa el control de cámara. El control de construcción permite recorrer el trazado; el de revolución muestra el barrido angular. El punto T es auxiliar y se mueve sobre una construcción sin alterar los datos del problema. El botón SVG exporta la vista actual. Las soluciones de los PDF contienen todos los pasos, aunque en la web todavía no los hayas abierto.

Las preferencias de tema y los ejercicios marcados se guardan localmente en el navegador; no se envían a ningún servidor. Los archivos de la web no hacen solicitudes a servicios externos.
