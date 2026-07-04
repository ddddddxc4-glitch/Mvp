# 01 — Product Overview

## What is ProfitLens?

ProfitLens is a **Shopify embedded SaaS app** that detects hidden profit leaks
for merchants. It syncs a store's recent orders, runs heuristic analysis over
them, and surfaces actionable "profit leaks" — places where the merchant is
silently losing margin — in an embedded dashboard inside the Shopify admin.

Target user: small/medium Shopify merchants who don't have an analyst and
don't realize how much money they lose to discounts, refunds, and shipping.

## V1 value proposition

> "Install the app, and within minutes see exactly where your store bled money
> in the last 90 days — with an estimated dollar amount attached to each leak."

## The four leak detectors (V1 scope — final)

All detection is pure heuristics over locally-synced order data
(implemented in `apps/api/src/services/leak-detection.service.ts`):

| Leak type | Trigger | Severity basis |
| --- | --- | --- |
| `DISCOUNT_OVERUSE` | A discount code used ≥ 5 times, ≥ 100 (currency) in total discounts, and average discount rate ≥ 25% of subtotal | total discount amount |
| `HIGH_REFUND_PRODUCT` | A product appearing in ≥ 5 orders where ≥ 10% of those orders were refunded | attributed refund amount |
| `UNPROFITABLE_ORDER` | ≥ 3 orders where discounts + refunds exceed the net amount collected | combined estimated loss |
| `FREE_SHIPPING_LOSS` | Orders combining free shipping with discounts ≥ 25%, ≥ 50 (currency) in total | total discounts on affected orders |

Severity mapping (universal): `>= 1000 → HIGH`, `>= 250 → MEDIUM`, else `LOW`.

Analysis window: **90 days** (`ANALYSIS_WINDOW_DAYS`), matching the order sync
window (`SYNC_WINDOW_DAYS` in `order-sync.service.ts`).

## V1 user journey (target, end-to-end)

1. **Install** — merchant hits `GET /auth?shop=x.myshopify.com`, approves OAuth,
   app stores the token, registers webhooks, and enqueues an initial 90-day
   order sync.
2. **Sync** — the worker pulls orders from the Shopify Admin REST API into
   Postgres, then triggers leak analysis.
3. **Dashboard** — merchant opens the embedded app in Shopify admin. App Bridge
   provides a session token; the frontend calls the API and renders:
   - summary metrics (revenue, discounts, refunds, estimated total leak)
   - the list of open leaks sorted by estimated loss
   - sync status / "analyzing your store" state while the initial sync runs
4. **Act** — merchant reads each leak's description, and marks leaks as
   **Dismissed** or **Resolved** (or reopens them). A manual **Re-sync** button
   re-runs sync + analysis on demand.
5. **Stay current** — `orders/create` and `orders/updated` webhooks keep order
   data fresh; a scheduled re-analysis keeps leaks up to date.
6. **Uninstall** — `app/uninstalled` webhook deactivates the shop and clears
   its access token. GDPR webhooks handle data requests/redaction.

## Explicit V1 non-goals

Do **not** build these; they are out of scope for V1:

- COGS / true profit margin tracking (V1 estimates only from order data)
- Multi-user accounts, roles, or permissions (auth is shop-scoped only)
- Billing / subscription plans (no Shopify Billing API in V1)
- Email/Slack notifications
- Any leak detectors beyond the four listed above
- Non-Shopify platforms
