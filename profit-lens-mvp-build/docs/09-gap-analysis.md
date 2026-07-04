# 09 — Gap Analysis: Implemented vs. Missing

**This is the authoritative checklist.** Future sessions: scan the repo,
re-verify each row, implement only unchecked items, then update this file.

Legend: ✅ implemented & verified · ❌ missing · 🟡 partial

## Backend — API (`apps/api`)

| # | Component | Status | Location / notes |
| --- | --- | --- | --- |
| B1 | Env validation (zod, fail-fast) | ✅ | `src/config/env.ts` |
| B2 | Logger / Prisma / Redis factories | ✅ | `src/lib/` |
| B3 | DI container + dispose | ✅ | `src/container.ts` |
| B4 | Fastify app (CORS, cookies, rate limit, raw body, error handler) | ✅ | `src/http/app.ts` |
| B5 | Error hierarchy | ✅ | `src/http/errors.ts` |
| B6 | Session-token verification + `authenticate` plugin | ✅ | `src/http/session-token.ts`, `src/http/plugins/authenticate.ts` |
| B7 | Health routes (live + ready) | ✅ | `src/http/routes/health.routes.ts` |
| B8 | OAuth routes (begin + callback) | ✅ | `src/http/routes/auth.routes.ts` |
| B9 | Webhook receiver (HMAC + dedupe + enqueue) | ✅ | `src/http/routes/webhook.routes.ts` |
| B10 | Embedded API routes (dashboard, leaks list/patch, manual sync) | ✅ | `src/http/routes/api.routes.ts` |
| B11 | Repositories (shop, order, profit-leak, webhook-event) | ✅ | `src/repositories/` |
| B12 | AuthService / OrderSyncService / LeakDetectionService / DashboardService | ✅ | `src/services/` |
| B13 | Shopify client + HMAC verify utilities | ✅ | `src/shopify/` |
| B14 | Queue definitions + typed payloads | ✅ | `src/queue/queues.ts` |
| B15 | API server entry with graceful shutdown | ✅ | `src/server.ts` |

## Backend — Worker (see 05 for the full spec)

| # | Component | Status | Notes |
| --- | --- | --- | --- |
| W1 | `src/worker.ts` entry point (BullMQ Workers, shutdown) | ❌ | referenced by `dev:worker`, `start:worker`, docker-compose |
| W2 | `order-sync` processor (syncShop → chain leak-analysis) | ❌ | `src/queue/processors/order-sync.processor.ts` |
| W3 | `leak-analysis` processor | ❌ | `src/queue/processors/leak-analysis.processor.ts` |
| W4 | `webhook-processing` processor with topic routing | ❌ | orders/create, orders/updated, app/uninstalled |
| W5 | GDPR topic handlers (customers/data_request, customers/redact, shop/redact) | ❌ | shop/redact needs `ShopRepository.deleteByDomain` |
| W6 | Scheduled daily re-sync (repeatable job over active shops) | ❌ | needs `ShopRepository.findAllActive` |

## Database

| # | Component | Status | Notes |
| --- | --- | --- | --- |
| D1 | Prisma schema (all 5 tables, enums, indexes) | ✅ | `prisma/schema.prisma` — schema is V1-final |
| D2 | Initial migration committed | ❌ | `prisma/migrations/` does not exist |

## Frontend (`apps/web` — see 07 for the full spec)

| # | Component | Status | Notes |
| --- | --- | --- | --- |
| F1 | package.json with final dependency set | ✅ | Vite/React/Polaris/App Bridge/SWR/Router |
| F2 | `index.html`, `vite.config.ts`, `tsconfig.json` | ❌ | |
| F3 | App shell (`main.tsx`, `App.tsx`, Polaris AppProvider, Router) | ❌ | |
| F4 | API client with App Bridge session token (`lib/api.ts`, `lib/types.ts`) | ❌ | |
| F5 | SWR hooks (dashboard, leaks, leak actions, sync) | ❌ | |
| F6 | DashboardPage (sync banner, summary cards, top leaks, re-sync) | ❌ | |
| F7 | LeaksPage (status tabs, leak list, dismiss/resolve/reopen) | ❌ | |
| F8 | Empty/error/loading states | ❌ | |

## Infrastructure & tooling

| # | Component | Status | Notes |
| --- | --- | --- | --- |
| I1 | docker-compose (postgres, redis, api, worker, web) | ✅ | root `docker-compose.yml` |
| I2 | `apps/api/Dockerfile` | ❌ | referenced by compose; spec in 08 |
| I3 | `apps/web/Dockerfile` | ❌ | referenced by compose; spec in 08 |
| I4 | `.env.example` | ❌ | list all vars from 08 |
| I5 | Root README (setup instructions) | ❌ | |

## Testing (vitest configured, zero tests exist)

| # | Component | Status | Priority targets |
| --- | --- | --- | --- |
| T1 | `leak-detection.service` unit tests (all 4 detectors, thresholds, severity) | ❌ | highest value |
| T2 | `mapShopifyOrder` unit tests (refund summing, defaults) | ❌ | |
| T3 | `verify.ts` + `session-token.ts` unit tests (HMAC, JWT claims) | ❌ | security-critical |
| T4 | Webhook route integration test (dedupe, bad HMAC → 401) | ❌ | |

## Recommended implementation order

1. **D2** — initial Prisma migration (everything depends on a real DB).
2. **W1–W4** — worker entry + three processors (makes install → sync →
   analysis actually work end-to-end).
3. **F2–F8** — the entire frontend (the product is invisible without it).
4. **W5–W6** — GDPR handlers + scheduled re-sync (app-store requirements).
5. **I2–I5** — Dockerfiles, `.env.example`, README.
6. **T1–T4** — tests.

## Allowed small additions (do not exceed)

- `ShopRepository.findAllActive(): Promise<Shop[]>` (for W6)
- `ShopRepository.deleteByDomain(shopDomain: string)` (for W5 shop/redact)

Everything else needed for V1 already exists in the service/repository layer.
