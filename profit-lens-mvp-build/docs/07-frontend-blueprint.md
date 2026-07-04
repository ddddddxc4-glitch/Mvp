# 07 — Frontend Blueprint (`apps/web`)

## Current state

Only `apps/web/package.json` exists. Dependencies are already chosen and must
be used as-is: **Vite 6 + React 18 + React Router 6 + SWR 2 + Shopify Polaris
13 + App Bridge React 4 + TypeScript 5 + Vitest 3**. The entire source tree,
Vite/TS configs, and `index.html` are missing.

## Target structure

```
apps/web/
├── index.html                     # loads App Bridge CDN script + root div
├── vite.config.ts                 # @vitejs/plugin-react; port 3000; env prefix VITE_
├── tsconfig.json                  # strict, react-jsx, bundler resolution
└── src/
    ├── main.tsx                   # ReactDOM root → <AppProvider (Polaris i18n)> → <BrowserRouter> → <App/>
    ├── App.tsx                    # routes + Polaris Frame
    ├── lib/
    │   ├── api.ts                 # fetch wrapper: gets session token, sets Authorization header, parses { error } shape
    │   └── types.ts               # DashboardSummary, LeakDto, LeakStatus etc. (mirror 04-api-reference)
    ├── hooks/
    │   ├── use-dashboard.ts       # SWR: GET /api/dashboard (poll every ~10s while syncStatus !== COMPLETED)
    │   ├── use-leaks.ts           # SWR: GET /api/leaks?status=
    │   └── use-leak-actions.ts    # PATCH /api/leaks/:id + POST /api/sync with SWR mutate
    ├── pages/
    │   ├── DashboardPage.tsx      # route "/"
    │   └── LeaksPage.tsx          # route "/leaks"
    └── components/
        ├── SummaryCards.tsx
        ├── LeakList.tsx
        ├── LeakCard.tsx (or LeakRow)
        ├── SyncBanner.tsx
        └── EmptyState.tsx
```

## Environment (build-time, see docker-compose args)

- `VITE_SHOPIFY_API_KEY` — App Bridge api key (must match backend `SHOPIFY_API_KEY`).
- `VITE_API_URL` — base URL of the Fastify API (backend `APP_URL`).

## App Bridge integration

- App Bridge v4: include the CDN script in `index.html` with
  `data-api-key` = `VITE_SHOPIFY_API_KEY` (v4 pattern; no `<Provider>` config object).
- Session token: v4 patches `window.fetch` inside the admin — but since the API
  is on a different origin, `lib/api.ts` must explicitly attach the token:
  `const token = await window.shopify.idToken()` →
  `Authorization: Bearer ${token}` on every request to `VITE_API_URL`.
- 401 responses → show a "session expired / reopen the app" Polaris Banner.

## Pages & features (complete V1 dashboard scope)

### DashboardPage (`/`)
1. **SyncBanner** — from `summary.shop.syncStatus`:
   - `PENDING`/`SYNCING`: info banner + Polaris `Spinner` ("Analyzing your
     store's last 90 days…"), SWR polling until COMPLETED.
   - `FAILED`: critical banner with a "Retry sync" button (`POST /api/sync`).
2. **SummaryCards** — 4 metric cards from `summary.totals`:
   estimated total leak (primary, tone-critical), total revenue,
   total discounts, total refunded. Money formatted with
   `Intl.NumberFormat` using `summary.shop.currencyCode`. Subtitle:
   "last {windowDays} days • {orderCount} orders".
3. **Top open leaks** — top 5 from `GET /api/leaks?status=OPEN` with a
   "View all" link to `/leaks`.
4. **Page actions** — "Re-sync data" button → `POST /api/sync` → toast
   "Sync queued" → revalidate dashboard.
5. **EmptyState** — when COMPLETED and `openLeakCount === 0`:
   "No profit leaks detected" positive empty state.

### LeaksPage (`/leaks`)
1. Polaris `Tabs` or `ChoiceList` filter: Open / Dismissed / Resolved / All
   (maps to `?status=`).
2. **LeakList** — each leak shows:
   - severity `Badge` (LOW→default, MEDIUM→attention/warning, HIGH→critical),
   - type label (humanized: "Discount overuse", "High-refund product",
     "Unprofitable orders", "Free shipping loss"),
   - title, description, formatted `estimatedLossAmount`, `detectedAt` date.
3. Row actions by status:
   - OPEN → "Dismiss" (`DISMISSED`) and "Mark resolved" (`RESOLVED`),
   - DISMISSED/RESOLVED → "Reopen" (`OPEN`).
   All via `PATCH /api/leaks/:id`, optimistic SWR mutate, toast on success,
   error Banner on failure.
4. Empty states per tab.

## Conventions

- All data fetching through SWR hooks — never fetch in `useEffect`.
- Polaris components only; no custom CSS framework.
- Money is never parsed to float for display — format the string via
  `Intl.NumberFormat(undefined, { style: "currency", currency })` on
  `Number(amount)` at the last moment, display only.
- Types in `lib/types.ts` mirror the API DTOs exactly (04-api-reference.md).
- Tests: vitest for `lib/api.ts` token/error handling and leak-status hooks.
