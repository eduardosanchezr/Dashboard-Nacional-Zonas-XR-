# Zonas XR: impacto y uso

Dashboard de estadísticas nacionales de Zonas XR (Tec de Monterrey). Es un sitio estático: una sola página que lee el export de reservas de Mostla (.xls, .xlsx o .csv) directamente en el navegador y recalcula todo.

- Trae precargado el periodo 11-ago → 4-dic-2026 (solo agregados: sin nombres ni correos).
- Para actualizar: abre la página y arrastra el export nuevo. Los números cambian al momento.
- El archivo **no se sube a ningún servidor**: se procesa en el navegador de quien lo abre. Quien visite la página sin subir nada ve el periodo precargado.
- Opcional: sube un segundo archivo para comparar periodos, y filtra por fechas.

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub (por ejemplo `zonas-xr-dashboard`).
2. Sube el contenido de esta carpeta a la raíz del repositorio: `index.html`, `vendor/`, `.nojekyll` y este `README.md`.
3. En el repositorio: Settings → Pages → Build and deployment → Source: *Deploy from a branch* → Branch: `main`, carpeta `/ (root)` → Save.
4. En uno o dos minutos queda en `https://<tu-usuario>.github.io/<nombre-del-repo>/`.

## Cambiar el periodo precargado

El periodo que ven todos al abrir la página está dentro de `index.html`. Si quieres que el cierre del siguiente periodo quede precargado, pídele a Claude el `index.html` actualizado con el export nuevo y reemplaza ese archivo en el repositorio. Si no lo cambias, el dashboard sigue funcionando: solo hay que subir el Excel cada vez.

## Privacidad

- Los exports de Mostla traen correos y nombres. **No los subas al repositorio**: la página es pública.
- Esta página nunca guarda el archivo que subes.
- Si el repositorio es privado, GitHub Pages solo publica en planes de pago; en uno gratuito el repositorio debe ser público.

## Reglas de conteo

Están en la parte de abajo de la página (sección "Reglas"). Son las mismas que usa el reporte en Excel.

## Licencias

`vendor/xlsx.full.min.js` es SheetJS Community Edition 0.18.5 (Apache-2.0), ver `vendor/XLSX-LICENSE.txt`.
