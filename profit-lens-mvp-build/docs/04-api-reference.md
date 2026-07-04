# 04 — HTTP API Reference

Base: the Fastify server (`apps/api`, port 4000). All routes are registered in
`src/http/app.ts`. Error shape (all endpoints): `{ "error": { "code", "message" } }`.
Global rate limit: 120 req/min per IP.

## Health (implemented — `health.routes.ts`)

| Method | Path | Auth | Response |
| --- | --- | --- | --- |
| GET | `/health` | none | `{ status: "ok" }` (liveness) |
| GET | `/health/ready` | none | 200/503 `{ status, checks: { database, redis } }` (readiness) |

## OAuth (implemented — `auth.routes.ts`)

| Method | Path | Auth | Behavior |
| --- | --- | --- | --- |
| GET | `/auth?shop=x.myshopify.com` | none | Validates domain, sets signed `shopify_oauth_state` cookie (httpOnly, sameSite=lax, 10 min), 302 → Shopify authorize URL. |
| GET | `/auth/callback?shop&code&state&hmac` | none | Verifies query HMAC + state cookie, `completeInstall`, enqueues `initial-sync:{shopId}` order-sync job, 302 → `https://{shop}/admin/apps/{SHOPIFY_API_KEY}` (or `WEB_URL` without `host` param). |

## Webhooks (implemented — `webhook.routes.ts`)

| Method | Path | Auth | Behavior |
| --- | --- | --- | --- |
| POST | `/webhooks/shopify` | HMAC (`X-Shopify-Hmac-Sha256` over raw body) | Requires headers hmac/topic/shop-domain/webhook-id (else 401). Dedupes by webhook id → 200 `{status:"duplicate"}`. Otherwise enqueues `webhook-processing` job → 200 `{status:"queued"}`. |

One endpoint receives **all** topics; the topic is routed in the worker (see 05).

## Embedded app API (implemented — `api.routes.ts`)

All require `Authorization: Bearer <App Bridge session token>` (verified by the
`authenticate` preHandler; 401 `UNAUTHORIZED` if missing/invalid/uninstalled shop).

### GET `/api/dashboard`
Returns `DashboardSummary`:

```json
{
  "shop": { "shopDomain": "x.myshopify.com", "currencyCode": "USD",
            "syncStatus": "COMPLETED", "lastSyncAt": "ISO|null" },
  "totals": { "orderCount": 123, "totalRevenue": "45678.90",
              "totalDiscounts": "1234.56", "totalRefunded": "789.00",
              "estimatedTotalLeak": "2345.67" },
  "openLeakCount": 4,
  "windowDays": 90
}
```

### GET `/api/leaks?status=OPEN|DISMISSED|RESOLVED`
Optional status filter (400 `BAD_REQUEST` on invalid value). Returns
`{ "leaks": LeakDto[] }` sorted by estimated loss desc, then detectedAt desc.

`LeakDto`: `{ id, type, severity, status, title, description,
estimatedLossAmount: "123.45", currencyCode, detectedAt: ISO }`.

### PATCH `/api/leaks/:id`
Body `{ "status": "OPEN" | "DISMISSED" | "RESOLVED" }`. Shop-scoped lookup;
404 `NOT_FOUND` if the leak doesn't belong to the shop. Returns `{ "leak": LeakDto }`.

### POST `/api/sync`
Enqueues a manual re-sync (`jobId: manual-sync:{shopId}:{timestamp}`).
Returns **202** `{ "status": "queued" }`.

## Required additions for complete V1

These follow the same patterns and must be added (see 09 for the checklist):

1. **GDPR compliance webhooks** — Shopify requires three mandatory topics.
   They arrive on the same `/webhooks/shopify` endpoint (no new route); the
   worker must handle topics `customers/data_request`, `customers/redact`,
   `shop/redact` (see 05 and 06). No API changes needed beyond worker handlers.
2. *(Optional, only if frontend needs it)* nothing else — the four `/api/*`
   endpoints above are sufficient for the entire V1 dashboard.
