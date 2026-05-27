# Estructura del paquete

```
deploy/
├── index.html              ← tu app (con bugs corregidos)
├── manifest.json           ← PWA manifest
├── sw.js                   ← service worker
├── netlify.toml            ← config de Netlify (headers + redirects)
├── _headers                ← permissions para cámara OCR
├── _redirects              ← SPA fallback
├── icons/
│   ├── icon-192.png
│   ├── icon-512.png
│   └── icon-maskable-512.png
│
├── supabase/               ← ESTO NO SE SUBE A NETLIFY
│   ├── sql/
│   │   ├── 01_schema.sql       ← corre en Supabase SQL Editor
│   │   ├── 02_rls.sql          ← corre después de 01
│   │   └── 03_admin_setup.sql  ← te marca como admin
│   └── functions/
│       ├── _shared/
│       │   ├── auth.ts
│       │   └── cors.ts
│       ├── create-stripe-checkout/index.ts
│       ├── create-mp-payment/index.ts
│       ├── verify-payment/index.ts
│       ├── stripe-webhook/index.ts
│       ├── mp-webhook/index.ts
│       └── scan-ocr/index.ts
│
└── DEPLOY-NETLIFY.md       ← guía paso a paso (LÉELA)
```

## Qué hace cada archivo en `supabase/functions/`

| Función | Llamada desde | Hace |
|---|---|---|
| `create-stripe-checkout` | App → al tocar "Pagar con tarjeta" | Crea sesión Stripe, devuelve URL para redirigir |
| `create-mp-payment` | App → "Pagar con Mercado Pago" | Crea preference MP, devuelve URL de checkout |
| `verify-payment` | App al regresar de un pago | Consulta DB; si no encuentra, llama a Stripe/MP en vivo |
| `stripe-webhook` | Stripe → cuando un pago se completa | Marca `premium=true` en la DB (única forma confiable) |
| `mp-webhook` | Mercado Pago → cuando un pago se aprueba | Igual que Stripe pero para MP |
| `scan-ocr` | App → al capturar foto del cromo | Proxy a OCR.Space, devuelve el código detectado |

## Antes de subir a Cloudflare Pages

```bash
# Quitar la carpeta supabase/ y los .md del bundle de frontend
cd deploy
mv supabase ../supabase-backend
mv DEPLOY-CLOUDFLARE.md ../
mv README.md ../
```

Y de la otra carpeta corres los SQL y deploys de Edge Functions (instrucciones en `DEPLOY-CLOUDFLARE.md`).
