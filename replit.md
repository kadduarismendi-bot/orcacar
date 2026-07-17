# Orça Car

Marketplace de orçamentos de reparo automotivo para motoristas de todo o Brasil. Motoristas postam pedidos de orçamento e oficinas cadastradas enviam propostas competitivas.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string
- Optional env: `ADMIN_REPLIT_USERNAME` — email of the admin user (site owner) who can delete any workshop and activate subscriptions

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Auth: Replit Auth (OpenID Connect + PKCE), sessions stored in PostgreSQL
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)
- Frontend: React 19 + Vite, Wouter, TailwindCSS, shadcn/ui

## Where things live

- `lib/db/src/schema/` — DB tables: workshops, quoteRequests, proposals, reviews, auth (sessions + users)
- `lib/api-spec/openapi.yaml` — source of truth for API contracts
- `lib/api-client-react/src/generated/` — Orval-generated React Query hooks
- `lib/api-zod/src/generated/` — Orval-generated Zod schemas
- `lib/replit-auth-web/` — browser auth hook (`useAuth()`)
- `artifacts/api-server/src/routes/` — Express route handlers
- `artifacts/api-server/src/lib/auth.ts` — session management, OIDC config
- `artifacts/api-server/src/middlewares/authMiddleware.ts` — loads user from session on every request
- `artifacts/orcacar-rs/src/pages/` — React pages

## Architecture decisions

- Auth is handled via Replit OIDC (login/callback/logout routes on the server). Sessions stored in PostgreSQL `sessions` table.
- Workshop owners are linked by `ownerUserId` (Replit user ID) stored on the workshop record.
- Admin is identified by matching `req.user.email` against `ADMIN_REPLIT_USERNAME` env var.
- Proposals can only be posted by the owner of the sending workshop (server enforces this).
- Workshop deletion: only the owner or admin can delete a workshop.
- imageUrls stored as JSON text in DB, parsed to string[] in API responses.

## Product

- **Motoristas**: Postam pedidos de orçamento (com fotos), veem propostas recebidas por pedido.
- **Oficinas**: Fazem login, cadastram sua oficina, acessam painel com todos pedidos em aberto, enviam propostas com valor e prazo.
- **Admin (dono do site)**: Pode excluir qualquer oficina e ativar assinaturas via `POST /api/workshops/:id/activate`.

## User preferences

- All UI text in Brazilian Portuguese.
- Dark theme (black/yellow primary color).

## Gotchas

- Existing workshops in DB have `ownerUserId = null` since they were created before auth existed. They cannot be deleted by anyone except admin.
- Workshop owners need an active subscription to send proposals (checked in the Painel UI; server currently does not block it but the button is disabled).
- React overrides in root package.json set to "19.1.0" (required for Uppy v5 peer dep compatibility).

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
- See the `replit-auth` skill for auth flow details
