# Castillos Mágicos Los Luises

Sitio de alquiler de inflables y juegos para cumpleaños en San Martín de los Andes y Junín de los Andes. Catálogo de combos y juegos sueltos, armado del pedido y consulta de disponibilidad por WhatsApp.

## Estructura
- `index.html` — la página (HTML, CSS y JS en un solo archivo)
- `img/` — fotos de los juegos (reemplazar por fotos reales con el mismo nombre)
- `og.jpg` — imagen que aparece al compartir el link por WhatsApp/redes
- `favicon.svg` — ícono de la pestaña
- `vercel.json` — configuración de Vercel (caché de imágenes)

## Editar precios, número o nombre
Al principio del `<script>` en `index.html`, bloque `CONFIGURACIÓN (editar acá)`.
Ahí también están las horas: `horasBase` (3), `horasMax` (8) y `precioHoraExtra` (20000, se suma una vez por pedido por cada hora después de las 3).

## Deploy
Publicado en Vercel, conectado a este repo: cada push a `main` se publica solo.

Hecho por [F-C Web Studio](https://f-cwebstudio.vercel.app/).
