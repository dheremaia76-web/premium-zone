# Premium Zone

A multi-tenant, AI-powered automation SaaS. Businesses sign up, get a fully isolated
workspace, and use built-in AI to automate everyday work — image generation and editing,
auto-filled onboarding, "draft-for-me" copy, and a conversational setup copilot.

**Live:** https://premiumzone.com.au

---

## Architecture at a glance

```
                        ┌──────────────────────────┐
   Browser ───────────► │  web  (Next.js 15)       │  :3105
                        │  App Router · RSC · SSR  │
                        └────────────┬─────────────┘
                                     │ REST
                        ┌────────────▼─────────────┐
                        │  api  (NestJS, cluster×2) │  :3103
                        │  49 modules · RBAC · RLS  │
                        └───┬──────────────────┬────┘
                            │                  │ enqueue
              withTenant    │                  ▼
              Transaction   │        ┌───────────────────┐
                            │        │ worker (BullMQ)   │  fork
                            ▼        │ ai-chat · image   │
                  ┌───────────────┐  │ mail-intake · …   │
                  │ PostgreSQL 16 │◄─┴───────────────────┘
                  │  RLS · 104 e. │
                  └───────────────┘   ┌──────────┐
                                      │ Redis 7  │ :3102 (queues/cache)
                                      └──────────┘
```

Three PM2 processes: **api** (HTTP, cluster of 2, zero-downtime reload), **worker**
(BullMQ job processor, no HTTP), **web** (Next.js). Postgres 16 and Redis 7 run in
Docker on isolated host-local ports.

## How multi-tenancy actually works

Isolation is enforced at the **database**, not faked in application code:

- Every tenant-scoped table carries a `tenant_id` and a Postgres **Row-Level Security**
  policy: `WHERE tenant_id = current_setting('app.tenant_id', true)::uuid`.
- The app connects as a **non-superuser**, so RLS can't be bypassed.
- All tenant work runs through `TenantContextService.withTenantTransaction()`, which
  opens a transaction, binds the tenant id with `set_config(..., $1, ...)` — a **bound
  parameter, never string-interpolated SQL** — then runs the work inside that scope.
- Background jobs use the **same** wrapper, so a queue worker is as isolated as an HTTP
  request. One customer can never read another's rows.

## Component breakdown

| Area | What's in it |
|------|--------------|
| `apps/api/src/modules` | 49 feature modules — `ai-agents`, `platform-ai`, `image-studio`, `onboarding`, `people`, `lead-intake`, `payments`, `invoices`, `tenant-settings`, `tenant-sso`, … |
| `apps/api/src/common` | Tenant context / RLS, crypto, queue plumbing |
| `apps/api/src/auth` + `rbac` | JWT (access/refresh), TOTP 2FA, OAuth, 6 default roles |
| `apps/api/src/entities` | 104 TypeORM entities |
| `apps/api/src/migrations` | 93 versioned schema migrations |
| `apps/web/src/app` | App Router — `(protected)` (18 routes), `(public)` (login/signup/2FA), `api/` route handlers + webhooks |
| `infra/` | Docker (Postgres 16 + Redis 7), PM2 ecosystem, nginx, monitoring |

## Data model highlights

104 entities across clear domains, all tenant-scoped by RLS except global tables:

- **Tenancy** — `tenants`, `tenant_settings`, `tenant_branding`, `tenant_sso_config`
- **Identity** — `users`, `user_roles`, `user_permissions`
- **AI infra** — `ai_provider`, `ai_model`, `tenant_ai_config`, `tenant_ai_token_budget`, `ai_request_log`
- **Usage/billing** — `ai_request_log` → nightly rollup → `tenant_usage_summary`, `tenant_request_usage_daily`, `invoice`, `payment`
- **CRM** — `people`, `contact_note`, `lead_intake_submission`, email/SMS/messenger threads

## AI integration

- **Providers:** Anthropic, OpenAI, Google Gemini (each supports tenant BYOK *and* a
  platform-pooled key), OpenAI-compatible endpoints for DeepSeek / Moonshot-Kimi via a
  base-URL override, and FAL.ai for image generation.
- `ModelRouterService` resolves a model in priority order (tenant BYOK → platform pooled
  → platform default) and enforces per-model concurrency + a dollar budget.
- **Every** AI call is logged to `ai_request_log` (provider, model, tokens in/out, cost,
  outcome) — that's the backbone of usage metering and billing.
- **Fail-soft:** AI features propose, never block. A failed model call still lets the
  user's flow complete.

## Request flow — onboarding copilot

1. `POST /api/auth/signup` → creates `Tenant` + `User`, returns auth token.
2. User answers the onboarding interview → slot updates (RLS-scoped).
3. `OnboardingCopilotService` calls the **platform** AI (not tenant BYOK) to infer answers;
   the call is logged and charged against the platform budget.
4. `AutomationWizardService` proposes automation rules from the session; the UI lets the
   user accept them.

## Folder structure

```
apps/
  api/   src/{modules,entities,migrations,common,auth,rbac,config}  main.ts · worker.ts
  web/   src/app/{(protected),(public),api}  ·  src/lib
infra/   docker/postgres · pm2 · nginx · monitoring
docs/    scripts/
```

---

*Built and operated solo, end to end — data model, backend, frontend, infra, and the AI layer.*
