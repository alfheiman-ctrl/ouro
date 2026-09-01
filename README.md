# Atlas Visual de Patologías Constructivas — landing (visiondeobra.online)

```
index.html      la página completa (HTML + CSS + JS en un solo archivo)
assets/         imágenes en WebP, con variantes responsivas para mobile
vercel.json     caché de 1 año para /assets
```

## Publicar en Vercel
CLI: `npm i -g vercel` → dentro de esta carpeta `vercel` y luego `vercel --prod`.
Framework: **Other**. Sin build command ni output directory.

## Tracking
Píxel + script de UTMify en el `<head>` (pixelId `6a8096b6d51d208dfa21c93c`).
El píxel de Meta se configura DENTRO del panel de UTMify, no en esta página.

Regla de Initiate Checkout en UTMify: Integraciones → Pixel → Editar datos →
"Regra de Initiate Checkout" → Habilitada → detección por URL → `pay.hotmart.com`
(sin https:// y sin barra final).

## Imágenes responsivas (1 sep)
El hero y las 5 fichas del carrusel "vista previa" ahora sirven un archivo más
chico para pantallas angostas (`principal-600.webp`, `previa-0X-440.webp`) vía
`srcset`/`sizes`, y uno más grande para desktop. El navegador elige solo.
