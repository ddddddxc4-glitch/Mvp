# 05 — Background Jobs & Worker Blueprint

## Current state

Queue **producers** are fully implemented (`src/queue/queues.ts` + route/service
enqueues). The **consumer side is entirely missing**: there is no
`apps/api/src/worker.ts` even though `package.json` (`dev:worker`,
`start:worker`) and `docker-compose.yml` (`node dist/worker.js`) reference it.

## Queues (defined in `src/queue/queues.ts`)

| Queue name | Payload type | Producers |
| --- | --- | --- |
| `order-sync` | `{ shopId: string }` | `/auth/callback` (`initial-sync:{shopId}`), `POST /api/sync` (`manual-sync:{shopId}:{ts}`) |
| `leak-analysis` | `{ shopId: string }` | **worker only** (chained after successful sync) |
| `webhook-processing` | `{ topic, shopDomain, payload }` | `POST /webhooks/shopify` |

Default job options (already configured): 3 attempts, exponential backoff 5s,
remove on complete after 24h/1000 jobs, remove on fail after 7 days.

## Target worker architecture

```
apps/api/src/
├── worker.ts                          # entry point (MISSING)
└── queue/
    └── processors/                    # (MISSING)
        ├── order-sync.processor.ts
        ├── leak-analysis.processor.ts
        └── webhook.processor.ts
```

### `worker.ts` (entry point)

Mirrors `server.ts` exactly:

1. `createContainer()`
2. Create one BullMQ `Worker` per queue using `container.redis` as connection
   and `QUEUE_NAMES.*` constants. Sensible concurrency: `order-sync: 2`,
   `leak-analysis: 2`, `webhook-processing: 5`.
3. Attach `failed` / `completed` event logging via `container.logger`.
4. Graceful shutdown on SIGTERM/SIGINT: `await worker.close()` for each, then
   `container.dispose()`, `process.exit(0)`.

### `order-sync.processor.ts`

Handles `OrderSyncJobData { shopId }`:

1. `await services.orderSync.syncShop(shopId)` (handles its own
   SYNCING/COMPLETED/FAILED status transitions; throws on failure so BullMQ
   retries apply).
2. On success, enqueue `leak-analysis` with
   `jobId: leak-analysis:{shopId}:{Date.now()}` — **sync always chains into
   analysis**. This is the only place `leak-analysis` jobs are produced.

### `leak-analysis.processor.ts`

Handles `LeakAnalysisJobData { shopId }`:

1. `await services.leakDetection.analyzeShop(shopId)` (no-ops safely if shop
   missing/inactive/no orders).

### `webhook.processor.ts`

Handles `WebhookJobData { topic, shopDomain, payload }`. Topic routing:

| Topic | Handling |
| --- | --- |
| `orders/create`, `orders/updated` | Look up shop by domain (`repos.shop.findByDomain`); if active, `services.orderSync.upsertOrderFromWebhook(shop.id, payload as ShopifyOrder)`, then enqueue `leak-analysis` for the shop (debounced — e.g. `jobId: leak-analysis:webhook:{shopId}` with `delay` ~60s so bursts of orders coalesce). |
| `app/uninstalled` | `repos.shop.markUninstalled(shopDomain)` (sets inactive, clears token). Idempotent — swallow "not found". |
| `customers/data_request` | V1 stores no customer PII (orders keep only financial aggregates); log the request. |
| `customers/redact` | No customer PII stored; log and acknowledge. |
| `shop/redact` | Delete the shop row (`prisma.shop.delete` cascades orders, line items, leaks). Arrives 48h after uninstall. Requires a `deleteByDomain` method on `ShopRepository` (small, allowed addition). |
| unknown topic | Log warning, complete the job (do not retry). |

Webhook payload for orders is the Admin REST order resource — the existing
`mapShopifyOrder()` in `order-sync.service.ts` already maps it.

## Scheduling (required for "stay current")

On worker boot, register a **repeatable job** so analysis doesn't go stale:

- Queue: `order-sync`; for every active shop, or simpler for V1: a single
  repeatable "daily-sync" job (`pattern: "0 6 * * *"`) whose processor
  iterates active shops and enqueues per-shop `order-sync` jobs
  (`jobId: scheduled-sync:{shopId}:{yyyy-mm-dd}` for idempotency).
- Requires a `findAllActive()` method on `ShopRepository` (small, allowed addition).

## Rules

- Processors receive the `Container` (or the specific services) via factory
  functions, matching the route pattern: `createOrderSyncProcessor(container)`.
- Processors must be idempotent — BullMQ retries jobs up to 3 times.
- Never do Shopify API calls in the HTTP request path; only in the worker
  (exception: OAuth token exchange + webhook registration during install).
