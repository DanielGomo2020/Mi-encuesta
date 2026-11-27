# Mi-encuesta — archivos listos para GitHub Pages

Esta carpeta está organizada para publicarse directamente desde la raíz (`main / (root)`).

## Publicar
1. Descarga y descomprime este ZIP.
2. En GitHub abre el repositorio `Mi-encuesta`.
3. Sube **todo el contenido de esta carpeta** a la raíz del repositorio (no subas la carpeta contenedora).
4. Si GitHub pregunta si deseas reemplazar archivos, confirma.
5. En Settings → Pages, deja `Deploy from a branch`, branch `main` y folder `/(root)`.
6. Espera unos minutos y abre: https://danielgomo2020.github.io/Mi-encuesta/

## Archivo principal
`index.html` es la página de inicio del parcial de Fundamentos de Electricidad y Electrónica. Está en la raíz para que GitHub Pages no muestre 404.

## Importante sobre las respuestas
En el código actual de `index.html`, la constante `ENDPOINT` está vacía. La página permite contestar y revisar el parcial, pero **no guarda ni envía respuestas** hasta conectar un receptor (por ejemplo, Google Apps Script) y configurar su URL. No compartas una clave privada dentro de archivos públicos.

## Otros archivos
Se conservaron los recursos del proyecto original (CSS, JavaScript, dashboard, reporte, Apps Script, documentación e imágenes). El archivo ZIP interno se omitió para que no haya archivos comprimidos duplicados.
