# Atlas Visual de Patologías Constructivas — landing (visiondeobra.online)

```
index.html      la página completa (HTML + CSS + JS en un solo archivo)
assets/         imágenes en WebP
vercel.json     caché de 1 año para /assets
```

## Publicar en Vercel

CLI: `npm i -g vercel` → dentro de esta carpeta `vercel` y luego `vercel --prod`.
Framework: **Other**. Sin build command ni output directory.

Desde GitHub: *Add New → Project → Import*, framework **Other**, build vacío.

Dominio: *Settings → Domains* → `visiondeobra.online`.

## Tracking

El píxel de UTMify (`pixelId 6a8096b6d51d208dfa21c93c`) y el script de UTMs ya
están instalados en el `<head>`. El píxel de Meta se configura **dentro del panel
de UTMify**, no en esta página.

Para que dispare el Initiate Checkout: UTMify → Integraciones → Pixel → Editar
datos → "Regra de Initiate Checkout" → Habilitada → detección **por URL**, con el
valor `pay.hotmart.com`.

En el `<head>` queda un bloque de Meta Pixel opcional con `META_PIXEL_ID` vacío
(inerte). Si UTMify ya envía los eventos, déjalo vacío o bórralo para no duplicar.
