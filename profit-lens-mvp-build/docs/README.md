# ProfitLens V1 — Architecture Blueprint & Source of Truth

This directory is the **permanent source of truth** for ProfitLens V1 development.
It was produced by a full audit of the repository and defines both the **current
implementation** and the **complete target architecture** for a finished V1.

## How future AI sessions must use these docs

1. Read `01-product-overview.md` to understand what ProfitLens is.
2. Read `02-architecture.md` to understand the system design and conventions.
3. Scan the repository and compare it against `09-gap-analysis.md`
   (the authoritative implemented-vs-missing checklist).
4. Implement **only what is missing**, following the existing patterns exactly
   (manual DI via `container.ts`, repository/service layering, Zod validation,
   Fastify plugins, BullMQ queues).
5. Do **not** change the existing architecture, rename modules, introduce new
   frameworks, or invent features not described here.

## Document index

| Doc | Contents |
| --- | --- |
| [01-product-overview.md](./01-product-overview.md) | What ProfitLens is, target user, V1 feature scope |
| [02-architecture.md](./02-architecture.md) | System topology, layers, DI, conventions, data flows |
| [03-database.md](./03-database.md) | Prisma schema, every table, enum, index, and invariant |
| [04-api-reference.md](./04-api-reference.md) | Every HTTP endpoint (existing + required) |
| [05-background-jobs.md](./05-background-jobs.md) | Queues, worker blueprint, every job processor |
| [06-shopify-integration.md](./06-shopify-integration.md) | OAuth, session tokens, webhooks, Admin API client |
| [07-frontend-blueprint.md](./07-frontend-blueprint.md) | Complete spec of the embedded React/Polaris web app |
| [08-deployment.md](./08-deployment.md) | Docker, environment variables, local dev workflow |
| [09-gap-analysis.md](./09-gap-analysis.md) | **Authoritative checklist: implemented vs. missing** |

## Repository layout

```
profit-lens-mvp-build/
├── apps/
│   ├── api/                  # Fastify backend + BullMQ worker (@profitlens/api)
│   │   ├── prisma/schema.prisma
│   │   └── src/
│   │       ├── config/       # env validation (zod)
│   │       ├── container.ts  # composition root (manual DI)
│   │       ├── http/         # Fastify app, routes, plugins, errors
│   │       ├── lib/          # logger, prisma, redis factories
│   │       ├── queue/        # BullMQ queue definitions
│   │       ├── repositories/ # data access (Prisma)
│   │       ├── services/     # business logic
│   │       ├── shopify/      # Shopify Admin REST client + HMAC verification
│   │       ├── server.ts     # API entry point
│   │       └── worker.ts     # ← MISSING: worker entry point (see 05)
│   └── web/                  # ← MISSING: Vite + React + Polaris frontend source (see 07)
├── docker-compose.yml        # postgres, redis, api, worker, web
├── docs/                     # ← this documentation
├── package.json              # workspace root
└── pnpm-workspace.yaml
```

## Non-negotiable rules for future development

- Keep the manual DI pattern: everything is wired in `apps/api/src/container.ts`.
- Repositories are the only layer that touches Prisma. Services never import Prisma directly.
- Routes are thin: Zod-validate input, call a service, map to HTTP.
- All money values travel as **strings** at API boundaries and `Prisma.Decimal` in the DB.
- All Shopify inbound traffic is HMAC-verified (query HMAC for OAuth, body HMAC for webhooks).
- Webhooks are deduped via `WebhookEvent.webhookId` and processed asynchronously via BullMQ.
- ESM everywhere in the API (`"type": "module"`, `.js` import suffixes, NodeNext resolution).
