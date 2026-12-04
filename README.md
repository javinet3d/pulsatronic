# 🔴 Pulsatronic (PWA Chrome Completa + Offline + Sync Gmail)

Aplicación web empaquetada según la estructura `@packhtml`, con todos los archivos directamente en la carpeta raíz sin subcarpetas.

## Ficheros incluidos en raíz
- `index.html`: Aplicación completa **Pulsatronic** con icono y título en pantalla principal (pulsables para abrir descripción e instrucciones), base de datos offline (`IndexedDB` + `localStorage`), sincronización con Gmail (Firebase Auth + Realtime Database) y exportación/importación JSON en menú agrupado (`☰`).
- `manifest.json`: Manifiesto PWA completo para instalación nativa en Chrome.
- `sw.js`: Service Worker que precachea todos los recursos locales para funcionamiento offline.
- `favicon-32.png`, `icon-192.png` y `icon-512.png`: Iconos del personaje pulsando el botón rojo directamente en la raíz.
