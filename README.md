# Atlas Visual de Patologías Constructivas — visiondeobra.online

```
index.html                  landing principal (HTML + CSS + JS en un solo archivo)
protocolo-anti-17.html      upsell — ruta /protocolo-anti-17
protocolo-anti-13.html      upsell — ruta /protocolo-anti-13
protocolo-anti-9.html       upsell — ruta /protocolo-anti-9
gracias.html                página de gracias — ruta /gracias (para quien compra o rechaza el upsell)
assets/                     imágenes en WebP (de la landing)
vercel.json                 cleanUrls + caché de 1 año para /assets, sin caché para las páginas
```

## Publicar en Vercel
CLI: `npm i -g vercel` → dentro de esta carpeta `vercel` y luego `vercel --prod`.
Framework: **Other**. Sin build command ni output directory.

Gracias a `cleanUrls: true` en `vercel.json`, `protocolo-anti-17.html` queda
accesible en `/protocolo-anti-17` (sin `.html`), y así con las demás páginas.

## Tracking

**Landing (`index.html`):** Píxel + script de UTMify en el `<head>`
(pixelId `6a8096b6d51d208dfa21c93c`). El píxel de Meta se configura DENTRO
del panel de UTMify, no en esta página.

**Upsell (`protocolo-anti-*.html`):** solo el script ofuscado de UTMify
que propaga UTMs — sin pixel de conversión separado. Sin Meta Pixel, sin
Payt, sin ningún tracking adicional.

**Gracias (`gracias.html`):** ningún script, ningún tracking, ningún link.
Solo HTML + CSS estático.

Regla de Initiate Checkout en UTMify: Integraciones → Pixel → Editar datos →
"Regra de Initiate Checkout" → Habilitada → detección por URL → `pay.hotmart.com`
(sin https:// y sin barra final).

## Upsell — pendientes antes de publicar

- Confirmar en el panel de Hotmart que cada ruta (`/protocolo-anti-17`,
  `/protocolo-anti-13`, `/protocolo-anti-9`) realmente monta el Sales
  Funnel Widget correspondiente a esa oferta — las tres páginas usan el
  mismo `checkoutElements.init('salesFunnel')` genérico.
- Video VTurb: ID `vid-6a82bab88b149871ebb8e7e5` (cuenta
  `bfa033d6-804c-4683-a99a-9bd1c066c0ef`) ya está integrado en las 3
  páginas de upsell. Falta agregar el dominio `visiondeobra.online` en la
  aba Segurança del panel de VTurb, o el video no se reproducirá.
- La oferta se revela a los 301s (5:01) de reproducción real del video
  (evento `player:ready`, no un timeout ciego).
