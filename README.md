# Aviso de privacidad — Gemelo Fiscal

Página estática y autocontenida del aviso de privacidad de la aplicación **Gemelo Fiscal** (Android e iOS), operada por **AI Cistem Labs**.

- `index.html`: documento HTML estático sin JavaScript, cookies, formularios ni recursos externos.
- `_headers`: cabeceras HTTP de seguridad para Cloudflare Pages.
- `PENDIENTES.md`: lista de datos por completar y brechas frente a Google Play y Apple App Store.

## Ver en local

Abre `index.html` directamente en el navegador o levanta un servidor estático local:

```sh
python3 -m http.server 8000
```

Luego abre `http://localhost:8000` en tu navegador (puedes probar modo claro/oscuro y vista móvil desde las herramientas de desarrollo).

## Publicar en Cloudflare Pages

1. Sube la carpeta completa (`index.html` y `_headers`) mediante **Direct Upload** en Cloudflare Pages, o conecta un repositorio con esta carpeta como raíz sin comando de build.
2. Cloudflare Pages aplica automáticamente `_headers` en todas las rutas (`/*`).

## Publicar en Next.js / Vercel

1. Copia `index.html` dentro de `public/`:
   - `public/privacidad/index.html` (accesible en `/privacidad`), o
   - `public/privacidad.html` (accesible en `/privacidad.html`).
2. Agrega las cabeceras de seguridad en `vercel.json` en la raíz del proyecto (ajusta `source` según la ruta elegida):

```json
{
  "headers": [
    {
      "source": "/privacidad(.*)",
      "headers": [
        {
          "key": "Content-Security-Policy",
          "value": "default-src 'none'; style-src 'unsafe-inline'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'; upgrade-insecure-requests"
        },
        {
          "key": "Strict-Transport-Security",
          "value": "max-age=31536000; includeSubDomains; preload"
        },
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "Referrer-Policy",
          "value": "no-referrer"
        },
        {
          "key": "Permissions-Policy",
          "value": "accelerometer=(), autoplay=(), camera=(), geolocation=(), gyroscope=(), magnetometer=(), microphone=(), payment=(), usb=()"
        }
      ]
    }
  ]
}
```

Si prefieres configurarlas desde Next.js, coloca las mismas cabeceras en `async headers()` dentro de `next.config.js` / `next.config.mjs`.
