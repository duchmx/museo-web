# mucy.mx · Museo de la Canción Yucateca

Sitio web del Museo de la Canción Yucateca, A.C. (Mérida, Yucatán): agenda de conciertos (*Miércoles de Trova* y especiales), página por evento para compartir, código QR editable sin reimprimir y un panel de administración para gestionar todo desde el celular.

## Documentación

Léela antes de cambiar código:

- [`docs/contexto.md`](docs/contexto.md): para quién es el sitio, reglas de diseño, datos del museo, marca y pendientes de contenido.
- [`docs/ESTADO-DEL-PROYECTO.md`](docs/ESTADO-DEL-PROYECTO.md): cómo está construido, funcionalidades y decisiones técnicas.
- [`docs/operacion.md`](docs/operacion.md): deploys, variables de entorno, SSH y respaldos.
- [`public/brandbook.html`](public/brandbook.html): brandbook completo.

## Stack

- **Next.js 16** (App Router, React 19, CSS Modules) en **Vercel**. Deploy automático desde `main`.
- **API PHP/MySQL** propio en `hostinger-api/`, desplegado en Hostinger (`api.mucy.mx`).

## Desarrollo local

```bash
npm install
# crea .env.local con NEXT_PUBLIC_HOSTINGER_API_URL, HOSTINGER_API_KEY y REVALIDATE_SECRET
npm run dev
```

Abre http://localhost:3000. Ojo: esta versión de Next.js cambia APIs y convenciones respecto a versiones anteriores. Consulta `node_modules/next/dist/docs/` (ver `AGENTS.md`).
