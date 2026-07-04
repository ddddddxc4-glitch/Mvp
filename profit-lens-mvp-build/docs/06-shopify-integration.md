# 06 — Shopify Integration

## App type & configuration

- **Embedded public app** loaded inside the Shopify admin iframe.
- Scopes: `read_orders,read_products` (`SHOPIFY_SCOPES`, default in env schema).
- Admin API version: `2025-01` (`SHOPIFY_API_VERSION`) — REST Admin API.
- Frontend uses App Bridge v4 (`@shopify/app-bridge-react`) for session tokens.

Required Shopify Partner dashboard settings:
- App URL: `WEB_URL`
- Allowed redirection URL: `{APP_URL}/auth/callback`
- Mandatory compliance webhooks endpoint: `{APP_URL}/webhooks/shopify`

## OAuth install flow (implemented)

Authorization-code grant, implemented manually (no `@shopify/shopify-api` dependency — keep it that way):

1. `GET /auth?shop=` — domain validated by `isValidShopDomain`
   (`/^[a-zA-Z0-9][a-zA-Z0-9-]*\.myshopify\.com$/`), CSRF state (16 random
   bytes hex) in a **signed** cookie.
2. Redirect to `https://{shop}/admin/oauth/authorize?client_id&scope&redirect_uri&state`.
3. `GET /auth/callback` — verifies:
   - query HMAC (`verifyShopifyQueryHmac`: sorted `key=value` pairs joined by
     `&`, HMAC-SHA256 hex, timing-safe compare),
   - state cookie match.
4. `ShopifyClient.exchangeCodeForToken` → permanent offline token.
5. `ShopRepository.upsertOnInstall` (handles reinstall: reactivate + new token).
6. Currency fetched from `GET shop.json` (non-fatal on failure; defaults USD).
7. Webhook registration (non-fatal per-topic; 422 "already taken" tolerated).
8. Enqueue initial order sync; redirect into the admin app.

## Session-token auth for embedded requests (implemented)

`src/http/session-token.ts` verifies App Bridge JWTs without a JWT library:

- HS256 signature over `header.payload` with `SHOPIFY_API_SECRET` (timing-safe).
- Claims: `exp`/`nbf` with 10s skew, `aud === SHOPIFY_API_KEY`.
- Shop domain extracted from `dest` (`https://{shop}.myshopify.com`).
- The `authenticate` preHandler then requires an **active** installed shop.

## Webhooks

### Registered on install (implemented in `AuthService`)
`orders/create`, `orders/updated`, `app/uninstalled` → all to
`{APP_URL}/webhooks/shopify` (JSON format).

### Mandatory GDPR topics (NOT registered via API — configured in the Partner
dashboard; delivery still arrives at `/webhooks/shopify`)
`customers/data_request`, `customers/redact`, `shop/redact`.
Handling requirements are specified in 05 (webhook processor).

### Verification & idempotency (implemented)
- HMAC-SHA256 (base64) over the **raw body** — raw body is preserved by the
  custom content-type parser in `http/app.ts`.
- Dedupe by `X-Shopify-Webhook-Id` via `WebhookEventRepository.recordIfNew`.
- Response always < 5s: processing is deferred to the `webhook-processing` queue.

## Admin REST client (`src/shopify/client.ts`, implemented)

Minimal by design — only what V1 needs. Do not expand beyond:

| Method | Endpoint | Notes |
| --- | --- | --- |
| `exchangeCodeForToken` | `POST /admin/oauth/access_token` | |
| `getShopInfo` | `GET shop.json` | currency + name |
| `iterateOrders` | `GET orders.json?status=any&limit=250&created_at_min=` | async generator; cursor pagination via `Link: rel="next"` header parsing |
| `registerWebhook` | `POST webhooks.json` | tolerates 422 duplicates |

Rate limiting: retries 429 up to 5 times honoring `Retry-After`; one retry on 5xx.
Errors surface as `ShopifyApiError` with status code.

## Order payload mapping (implemented — `mapShopifyOrder`)

- `total_shipping_price_set.shop_money.amount` → `totalShipping`.
- `totalRefunded` = sum of refund transactions with `kind === "refund" &&
  status === "success"`.
- `processed_at ?? created_at` → `processedAt`.
- Missing numeric strings default to `"0"`; missing financial status →
  `"unknown"`; missing currency → `"USD"`.

The same mapping is used for both bulk sync pages and `orders/create|updated`
webhook payloads.
