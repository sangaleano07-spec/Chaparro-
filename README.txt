CHAPARRO PAREDES — Aplicación PWA (archivos en una única carpeta raíz)

Archivos: index.html, style.css, app.js, manifest.json, sw.js, icon-192.png, icon-512.png y README.txt.

Publicación:
1) Extraiga el ZIP y suba todos los archivos directamente a la raíz de un repositorio.
2) En GitHub, Configuración > Pages, configure publicación desde la rama principal y carpeta raíz.
3) Abra la URL HTTPS en Chrome Android. Cargue la app conectada inicialmente; luego podrá utilizar la caché offline.
4) Menú Chrome > Instalar aplicación / Añadir a pantalla principal.
5) Descargue respaldos JSON con Exportar respaldo y guárdelos fuera del repositorio.

Iconos: PNG de 192 y 512 píxeles, configurados en manifest.json.

Seguridad: este prototipo utiliza almacenamiento local sin cifrado ni autenticación. No guardar datos personales,
expedientes, documentos sensibles ni credenciales reales. GitHub Pages publica el contenido del sitio;
no suba respaldos ni datos reales al repositorio. Se requiere implementar y probar cifrado,
autenticación, almacenamiento documental seguro y recuperación antes del uso profesional.
