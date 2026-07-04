# 08 — Deployment & Environments

## Runtime processes

| Process | Entry | Command (prod) | Port |
| --- | --- | --- | --- |
| api | `apps/api/src/server.ts` | `node dist/server.js` | 4000 |
| worker | `apps/api/src/worker.ts` (missing) | `node dist/worker.js` | — |
| web | static Vite build | nginx (per compose: port 80 → host 3000) | 3000 |
| postgres | postgres:16-alpine | — | 5432 |
| redis | redis:7-alpine (`--maxmemory-policy noeviction`, required by BullMQ) | — | 6379 |

## Environment variables (validated in `src/config/env.ts`)

| Var | Required | Default | Purpose |
| --- | --- | --- | --- |
| `NODE_ENV` | no | development | |
| `PORT` / `HOST` | no | 4000 / 0.0.0.0 | API bind |
| `LOG_LEVEL` | no | info | pino level |
| `APP_URL` | **yes** | — | public URL of the API (OAuth redirect + webhook address) |
| `WEB_URL` | **yes** | — | public URL of the frontend (CORS + fallback redirect) |
| `DATABASE_URL` | **yes** | — | Postgres connection string |
| `REDIS_URL` | **yes** | — | Redis connection string |
| `SHOPIFY_API_KEY` / `SHOPIFY_API_SECRET` | **yes** | — | Partner app credentials |
| `SHOPIFY_SCOPES` | no | `read_orders,read_products` | |
| `SHOPIFY_API_VERSION` | no | `2025-01` | |
| `COOKIE_SECRET` | **yes** (≥ 32 chars) | — | signs the OAuth state cookie |

Frontend build args: `VITE_SHOPIFY_API_KEY`, `VITE_API_URL`.

**Gap**: there is no `.env.example` in the repo — one must be added listing all
of the above (see 09).

## Docker

`docker-compose.yml` exists and references two Dockerfiles that are **missing**:

### `apps/api/Dockerfile` (to create)
Multi-stage, pnpm workspace-aware:
1. Base `node:20-alpine` + corepack/pnpm.
2. Install with `pnpm --filter @profitlens/api... install --frozen-lockfile`.
3. `pnpm db:generate` (Prisma client), `pnpm --filter @profitlens/api build`.
4. Runtime stage: copy `dist/`, `node_modules`, `prisma/`; default CMD is
   overridden by compose (`dist/server.js` for api, `dist/worker.js` for worker).
5. Run `prisma migrate deploy` on startup (entrypoint) or as a separate step.

### `apps/web/Dockerfile` (to create)
1. Build stage: pnpm install, `VITE_*` build args as env, `pnpm --filter @profitlens/web build`.
2. Serve stage: `nginx:alpine` serving the Vite `dist/` on port 80, SPA
   fallback (`try_files $uri /index.html`).

## Local development (target workflow)

```bash
docker compose up postgres redis      # infra only
pnpm install
pnpm db:migrate                       # creates/apply migrations
pnpm dev:api                          # tsx watch server.ts  (port 4000)
pnpm dev:worker                       # tsx watch worker.ts
pnpm dev:web                          # vite dev server      (port 3000)
```

A tunnel (e.g. cloudflared/ngrok) is needed so Shopify can reach `APP_URL`
for OAuth callbacks and webhooks during development.

## Production notes

- API sets `trustProxy: true` — expects to run behind a TLS-terminating proxy.
- Cookies are `secure` only when `NODE_ENV=production`.
- Body limit is 2 MB (large order webhooks).
- Health probes: liveness `GET /health`, readiness `GET /health/ready`.
- The worker has no HTTP surface; monitor via logs / BullMQ metrics.
