# 02 — System Architecture

## Topology

Five runtime components (all declared in `docker-compose.yml`):

```
┌────────────────────────────┐        ┌──────────────────────────────┐
│ Shopify Admin (iframe)     │        │  Shopify Platform            │
│  └── web (Vite/React/      │        │   ├── OAuth                  │
│       Polaris, port 3000)  │        │   └── Webhooks               │
└───────────┬────────────────┘        └───────┬──────────────────────┘
            │ Bearer session token (JWT)      │ HMAC-signed POSTs
            ▼                                 ▼
┌─────────────────────────────────────────────────────────┐
│ api (Fastify, port 4000)  — apps/api/src/server.ts      │
│   /auth /auth/callback /webhooks/shopify /api/* /health │
└──────┬─────────────────────────────┬────────────────────┘
       │ Prisma                      │ BullMQ enqueue
       ▼                             ▼
┌──────────────┐              ┌──────────────┐
│ postgres:16  │              │ redis:7      │
└──────▲───────┘              └──────┬───────┘
       │ Prisma                      │ BullMQ consume
┌──────┴──────────────────────────────▼───────────────────┐
│ worker — apps/api/src/worker.ts (SAME package as api)   │
│   order-sync │ leak-analysis │ webhook-processing        │
└─────────────────────────────────────────────────────────┘
```

- **api** and **worker** are two entry points (`server.ts`, `worker.ts`) of the
  same `@profitlens/api` package sharing the same `Container`.
- **web** is a static Vite build served separately; it never talks to the DB.

## Layering (API package)

Strict one-directional dependencies:

```
http (routes, plugins)  →  services  →  repositories  →  prisma
        │                     │
        └────→ queues         └────→ shopify client
```

| Layer | Location | Rules |
| --- | --- | --- |
| Config | `src/config/env.ts` | Zod-validated, memoized `loadEnv()`. Fails fast at boot. |
| Lib | `src/lib/` | Factories only: `createLogger` (pino, redacts tokens), `createPrismaClient`, `createRedisConnection` (BullMQ-safe: `maxRetriesPerRequest: null`). |
| Composition root | `src/container.ts` | Manual DI. `createContainer()` wires env → logger → prisma → redis → queues → shopifyClient → repos → services and exposes `dispose()`. **All new dependencies must be added here.** |
| HTTP | `src/http/` | `buildApp(container)` builds Fastify with cookie, CORS (WEB_URL + `*.myshopify.com` + admin.shopify.com, credentials), rate limit (120/min), raw-body JSON parser (for webhook HMAC), centralized error handler mapping `AppError` → status codes. |
| Routes | `src/http/routes/` | Thin. Zod-validate → call service → shape response. Registered in `app.ts`: health, auth, webhook, api. |
| Auth plugin | `src/http/plugins/authenticate.ts` | preHandler verifying App Bridge session token (Bearer JWT); loads `Shop` onto `request.shop`; `requireShop()` accessor. |
| Services | `src/services/` | Business logic. Constructor-injected repos/clients/logger. No Prisma imports. |
| Repositories | `src/repositories/` | The only Prisma consumers. Idempotent upserts keyed on natural unique constraints. |
| Shopify | `src/shopify/` | `ShopifyClient` (minimal Admin REST: token exchange, shop info, paginated order iteration, webhook registration, 429/5xx retry) and `verify.ts` (query HMAC, webhook HMAC, shop-domain validation — all timing-safe). |
| Queue | `src/queue/queues.ts` | Queue names, typed job payloads, default job options (3 attempts, exp backoff 5s, auto-cleanup). |

## Existing services

| Service | Responsibility |
| --- | --- |
| `AuthService` | OAuth state, authorization URL, `completeInstall` (token exchange → shop upsert → currency fetch → webhook registration). |
| `OrderSyncService` | `syncShop` (90-day backfill via paginated Admin API, sync status transitions PENDING→SYNCING→COMPLETED/FAILED), `upsertOrderFromWebhook`, `mapShopifyOrder` (REST payload → `UpsertOrderInput`, computes `totalRefunded` from successful refund transactions). |
| `LeakDetectionService` | `analyzeShop`: loads 90 days of orders, runs the 4 detectors, upserts leaks (dedupe keys preserve DISMISSED status across re-detection). |
| `DashboardService` | Read-side: `getSummary` (90-day aggregates + open-leak totals), `listLeaks`, `updateLeakStatus`. Returns DTOs with money as strings. |

## Key data flows

### Install flow
`GET /auth` → validate shop domain → set signed state cookie (10 min) →
redirect to Shopify authorize → `GET /auth/callback` → verify query HMAC +
state cookie → `AuthService.completeInstall` → enqueue `initial-sync` job
(jobId `initial-sync:{shopId}`) → redirect into embedded admin app.

### Webhook flow
`POST /webhooks/shopify` → require headers (hmac, topic, shop-domain,
webhook-id) → verify HMAC over raw body → `WebhookEventRepository.recordIfNew`
(P2002 = duplicate → 200 "duplicate") → enqueue `webhook-processing` job →
200 "queued". (Always answers < 5s; processing is async.)

### Sync + analysis flow (worker — see 05)
`order-sync` job → `OrderSyncService.syncShop` → on success enqueue
`leak-analysis` job → `LeakDetectionService.analyzeShop`.

### Dashboard flow
Embedded frontend gets a session token from App Bridge → `Authorization:
Bearer <jwt>` → `authenticate` preHandler verifies HS256 signature, exp/nbf,
`aud === SHOPIFY_API_KEY`, extracts shop domain from `dest` → loads active
Shop → route handlers call `DashboardService`.

## Conventions (must be preserved)

- **ESM**: `"type": "module"`, NodeNext, relative imports carry `.js` suffix.
- **TypeScript strict** + `noUncheckedIndexedAccess` + `noImplicitOverride`.
- **Money**: strings at boundaries, `Prisma.Decimal(12,2)` in DB, `.toFixed(2)` on output.
- **Errors**: throw `AppError` subclasses (`UnauthorizedError`, `NotFoundError`, `BadRequestError`); the central handler shapes `{ error: { code, message } }`.
- **Logging**: pino via container; child request logs from Fastify; secrets redacted.
- **Idempotency**: order upsert on `(shopId, shopifyOrderId)`; leak upsert on `(shopId, type, dedupeKey)`; webhook dedupe on `webhookId`; queue jobIds for singleton jobs.
- **Naming**: DB snake_case via `@map`, TS camelCase.
- **Testing**: vitest is configured in both packages (`pnpm test`); tests live next to code or under `src/**/*.test.ts` (none exist yet — see 09).
