# Operación · Sitio web MuCY

Cómo se despliega, se respalda y se accede a cada pieza. **Este repositorio es público**: aquí no van contraseñas, llaves, IPs de servidor ni usuarios de hosting. Esos datos viven en la documentación privada del consultor y en el servidor.

---

## Piezas y dónde viven

| Pieza | Dónde | Cómo se actualiza |
|---|---|---|
| App Next.js (`src/`, `public/`) | Vercel, proyecto `museo-web` | Push a `main` → deploy automático a producción (`mucy.mx`) |
| API PHP (`hostinger-api/`) | Hostinger, hosting compartido, `api.mucy.mx` | Git deploy de hPanel desde este mismo repo |
| Base de datos MySQL | Hostinger (misma cuenta) | Desde `/admin` del sitio, o por SSH para mantenimiento |
| Imágenes subidas desde el admin | `hostinger-api/uploads/` en el servidor (fuera de git) | Las sube el admin |
| DNS | Cloudflare | Manual |
| Dominios | Vercel (Settings → Domains) | Manual |

## Variables de entorno (Vercel → Settings → Environment Variables)

| Variable | Para qué |
|---|---|
| `NEXT_PUBLIC_HOSTINGER_API_URL` | URL base del API (`https://api.mucy.mx/hostinger-api`). No es secreto. |
| `HOSTINGER_API_KEY` | Llave servidor-a-servidor; debe ser idéntica a `server_api_key` en `config.php`. Secreto. |
| `REVALIDATE_SECRET` | Protege `/api/revalidate` (revalidación on-demand tras editar en el admin). Secreto. |

Para desarrollo local, las mismas tres van en `.env.local` (ignorado por git).

> Quedan en Vercel variables heredadas de la integración de Supabase (`SUPABASE_*`, `POSTGRES_*`, `NEXT_PUBLIC_SUPABASE_*`). El código ya no las usa; se pueden quitar desinstalando la integración de Supabase en Vercel.

## Configuración que no está en git

En el servidor de Hostinger, dentro de `hostinger-api/`:
- `config.php`: credenciales de MySQL, hash de la contraseña del admin, `session_secret`, `server_api_key`. Plantilla en `hostinger-api/config.example.php`.
- `uploads/`: imágenes de los eventos.

Ambos están en `hostinger-api/.gitignore`, así que el Git deploy no los toca. Si algún día se pierden, hay que recrearlos a mano y restaurar desde respaldo.

## Acceso por SSH

La cuenta de Hostinger tiene SSH habilitado con llave (puerto 65002). El API queda en `~/domains/api.mucy.mx/public_html/hostinger-api`. Host, usuario y llave están en la configuración SSH del consultor, no aquí.

Para consultar la base sin exponer la contraseña, léela en el servidor desde `config.php`:

```bash
# en el servidor
cd ~/domains/api.mucy.mx/public_html/hostinger-api
php -r '$c = require "config.php"; echo $c["db"]["name"], PHP_EOL;'
```

## Respaldos

Un respaldo completo son dos partes del mismo momento:
1. **Base de datos:** `mysqldump --single-transaction --no-tablespaces` de la base del API, comprimido (`.sql.gz`).
2. **Imágenes:** copia de `hostinger-api/uploads/`. Los nombres de archivo (hash) deben conservarse, porque la base guarda las URLs con esos nombres.

Se guardan fuera del repo, en la carpeta de respaldos del consultor, una carpeta por fecha (`AAAA-MM-DD/`), con un `LEEME.txt` que explica cómo restaurar.

**Restaurar:** `gunzip -c mucy-db.sql.gz | mysql <base>` en el servidor, y copiar `uploads/` de vuelta a `hostinger-api/uploads/`.

## Antes de tocar algo sensible

- Esquema de la base: `hostinger-api/schema.sql` es la única fuente de verdad. Saca un respaldo antes de cualquier migración.
- Proxy del QR (`src/proxy.ts`): el QR impreso nunca debe fallar. Mantén la redirección 307 y el fallback a `/`.
- Fechas: todo pasa por `src/lib/events.ts` (hora de Mérida, UTC−6 fijo).
