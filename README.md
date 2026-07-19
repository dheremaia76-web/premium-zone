# Premium Zone

A multi-tenant, AI-powered automation SaaS. Businesses sign up, get a fully isolated
workspace, and use built-in AI to automate everyday work — image generation and editing,
auto-filled onboarding, "draft-for-me" copy, and a conversational setup copilot.

Built with tenant isolation, encryption, and auditability as first-class concerns — not
bolted on afterwards.

**Live:** https://premiumzone.com.au

---

## Security model

Isolation is enforced at the **database**, not faked in application code.

- **Row-Level Security on every tenant table.** Each tenant-scoped table carries a
  `tenant_id` and an RLS policy:
  `WHERE tenant_id = current_setting('app.tenant_id', true)::uuid`.
- **Non-superuser DB role.** The app connects as a non-superuser, so RLS cannot be
  bypassed — even a bug in application code can't read across tenants.
- **Bound parameters, never string-interpolated SQL.** Tenant context is set with
  `set_config(..., $1, ...)` as a bound parameter, closing off SQL-injection as a path to
  cross-tenant access.
- **Same rules for background jobs.** Every queue worker runs inside
  `TenantContextService.withTenantTransaction()` — the identical wrapper HTTP requests
  use — so isolation never leaks through the async path.

**Credentials & keys**
- **Tenant BYOK API keys are encrypted at rest**, resolved per-request, and **never
  logged or returned** in responses.
- **Platform-owned keys** are encrypted, metered against a budget, and **never exposed to
  tenant HTTP routes** — a one-way boundary between platform features and tenant features.

**Access control & sessions**
- **RBAC** with 6 default roles; platform-operator endpoints are gated at controller
  entry by `@PlatformAdminRoute()` + `@RequirePlatformRole()`, independent of module.
- **JWT per-user, per-tenant**; refresh tokens in secure httpOnly cookies.
- **TOTP 2FA**, configurable by the platform admin.

**Auditability**
- **Every AI call is logged** to `ai_request_log` (provider, model, tokens in/out, cost,
  outcome) — the same record that powers usage metering and billing.

### Per-tenant isolation & monitoring

Every tenant is metered and monitored **independently** — usage never mingles across
customers, from the raw request all the way to the billing rollup.

- **Independent metering.** Each AI request is written to `ai_request_log` under the
  tenant's own RLS scope. A nightly rollup produces that tenant's `tenant_usage_summary`
  and `tenant_request_usage_daily` time-series — computed only from rows that tenant owns.
- **Tenant-owned limits.** Each tenant carries its own `tenant_ai_token_budget` and
  `tenant_ai_model_allowlist`; budgets and allowed models are enforced per tenant, not
  globally.
- **No leakage by construction.** Usage reads run **inside** the tenant transaction, so a
  rollup physically cannot pull another tenant's rows. The one global reporting table is
  written through a separate, explicitly non-tenant path — the boundary is deliberate, not
  incidental.
- **Same isolation for async work.** Background jobs meter and monitor through the identical
  tenant-transaction wrapper, so nothing leaks through the queue.

### Layered enforcement (defense-in-depth)

A request touching tenant data passes **five independent checks** — any one of them alone
would contain a mistake in the others:

```
1. JWT            → identifies the user AND the tenant (per-tenant token)
2. RBAC guard     → role/permission checked at controller entry
3. RLS policy     → database refuses rows outside the tenant
4. Bound-param    → tenant id set via set_config(...,$1,...), never interpolated
   tenant binding
5. Budget / gate  → per-model concurrency + dollar budget before any AI spend
```

Isolation isn't trusted to a single layer. If application code has a bug, RLS still holds;
if a query is malformed, the non-superuser role still can't cross tenants.

### What this defends against

| Threat | Control |
|--------|---------|
| One tenant reading another's data | RLS + non-superuser role + shared transaction wrapper |
| Usage/metering bleeding across tenants | Per-tenant logging + rollup read inside tenant transaction |
| SQL injection → cross-tenant leak | Bound-parameter tenant context, no interpolated SQL |
| API-key leakage | Encrypted at rest, never logged, never returned |
| Privilege escalation to operator tools | Controller-entry RBAC guards |
| Runaway AI cost / abuse | Per-tenant budget + per-model concurrency, full audit log |
| A single failed layer | Four other independent checks still enforce isolation |

---

## Structure & discipline

A deliberately separated codebase — clear seams between HTTP, async work, and data:

- **3 processes, one job each** — `api` (HTTP, cluster of 2, zero-downtime reload),
  `worker` (BullMQ processor, no HTTP), `web` (Next.js). No process does two jobs.
- **49 feature modules** in the API, organized by domain, with a clean split between
  **tenant features** (BYOK AI, lead intake, CRM) and **platform features** (onboarding
  copilot, image studio, terms drafting) that never cross-contaminate.
- **93 versioned migrations** — schema is managed and reviewable, never auto-synced.
- **104 typed entities** — the data model is explicit, not ad-hoc.
- **Shared tenant/RLS/crypto plumbing** lives in `common/`, so every module inherits the
  same isolation and encryption guarantees instead of re-implementing them.

---

## AI touchpoints

AI isn't a single chat box bolted on — it's woven into the moments where it actually
saves time. Every touchpoint is **fail-soft**: it proposes, never blocks, and the flow
still completes if a model call fails.

| Where | What the AI does |
|-------|------------------|
| **Signup / onboarding** | A conversational copilot interviews the user and **auto-fills** their setup from a few plain answers |
| **Automation wizard** | Infers ready-to-use automation rules from the onboarding session — the user just accepts or edits |
| **Draft-for-me copy** | Generates first-draft text (descriptions, replies, brand copy) the user can keep or rewrite |
| **Brand copy** | Produces on-brand wording from the tenant's own details |
| **Image studio** | Generate and edit images from a chat-style interface (FAL.ai) |
| **Terms drafting** | Drafts T&Cs / policies from a website + tenant data |
| **Lead intake** | Classifies and enriches inbound leads as they arrive |
| **Help widget** | An embedded, tenant-scoped chat assistant |

Routing is centralized: `ModelRouterService` picks the model (tenant BYOK → platform
pooled → default), enforces per-model concurrency and a dollar budget, and logs every
call to `ai_request_log`.

## AI-guided onboarding

The goal is **time-to-value in minutes, not forms for an afternoon.** A new customer
doesn't fill in a long wizard by hand — the AI does the heavy lifting and they confirm.

```
1. Sign up            → email in, tenant + user created, workspace ready
2. Copilot interview  → a few plain-language questions
3. AI auto-fill       → copilot infers settings & brand details from the answers
4. Automation wizard  → AI proposes automation rules from the session
5. Review & accept    → user tweaks, confirms — done
```

- **Platform-owned AI** runs the copilot (not the tenant's own key), so onboarding works
  before a customer has configured anything.
- Each step is **RLS-scoped** and **audit-logged** like everything else — the guided path
  doesn't weaken the security model.
- Because every touchpoint is fail-soft, a slow or failed model call **never traps a new
  user** mid-signup.

## Standout features

- **True multi-tenancy** — database-enforced isolation (RLS + non-superuser), not
  application-layer filtering.
- **BYOK *and* pooled AI** — customers can bring their own provider keys, or use the
  platform's — with the same routing, budgeting, and metering either way.
- **Usage-metered AI billing** — every call priced and rolled up, so AI spend is
  transparent and chargeable.
- **AI-guided onboarding** — conversational setup that fills itself in.
- **White-label ready** — per-tenant branding and SSO.
- **Zero-downtime deploys** — clustered API with `wait_ready` reloads.

---

## Module map & tenant boundary

The API is ~47 modules, but they fall into **three clean layers**. What matters for
trust is *which layer a module lives in* — because that decides whether it can ever touch
a tenant's data.

```
┌───────────────────────────────────────────────────────────────┐
│ SHARED-CORE  (no tenant concept — infra every module builds on)│
│   common/tenant   TenantContextService · RLS binding           │
│   common/crypto   Tenant + Platform encryption (AES-256-GCM)   │
│   common/queue    BullMQ queues/workers                        │
│   common/concurrency  Redis semaphores (fair-share lanes)      │
│   auth · rbac · config · health · scheduling                   │
└───────────────┬───────────────────────────────┬───────────────┘
                │ every module depends inward    │
   ┌────────────▼─────────────┐     ┌────────────▼─────────────┐
   │ TENANT-OWNED  (RLS-scoped)│     │ PLATFORM-OWNED (operator) │
   │  ai-agents  people        │     │  platform-admin           │
   │  lead-intake  automation  │     │  platform-ai (pooled keys)│
   │  invoices  payments       │     │  onboarding copilot       │
   │  projects  proposals      │     │  image-studio (FAL)       │
   │  email · sms · messenger  │     │  ai-terms-drafting        │
   │  tenant-settings/branding │     │  ai-registry (catalog)    │
   │  tenant-sso  users  tags  │     │  module-catalog · pricing │
   │  documents  notifications │     │                           │
   │  help-widget  audit-log   │     │  uses PlatformEncryption  │
   │  …27 more                 │     │  + PlatformTokenBudget    │
   │  uses TenantEncryption    │     │  NEVER a tenant tx/key    │
   └───────────────────────────┘     └───────────────────────────┘
        connected to a tenant              disconnected from tenants
        (per-request RLS transaction)      (operator keys + budget only)
```

**The boundary is a hard rule, not a convention:**
- A **tenant-owned** module only ever reads/writes inside a
  `withTenantTransaction()` — so its data is physically confined to one tenant.
- A **platform-owned** module (onboarding copilot, image studio, terms drafting) uses the
  **operator's** encrypted keys and budget via `PlatformAiRequestService` /
  `PlatformEncryptionService`, and has **no tenant transaction** — it can't pull tenant
  rows even by accident.
- The two encryption services are separate on purpose: `TenantEncryptionService` never
  decrypts a platform key, and `PlatformEncryptionService` never decrypts a tenant key.

### The backbone every module leans on

A handful of core services carry the isolation guarantees so no module re-invents them:

| Service | Job | Who depends on it |
|---------|-----|-------------------|
| `TenantContextService` | Binds the current tenant + RLS transaction (AsyncLocalStorage) | ~all tenant modules |
| `ModelRouterService` | Picks AI model (BYOK → pooled → default), enforces gates | AI runtime, lead detector |
| `AiConcurrencyService` | Per-tenant fairness lanes (voice/chat/background) | agent runtime, worker |
| `TenantEncryptionService` | AES-256-GCM for tenant secrets at rest | AI config, OAuth, SMS/SSO |
| `GuardrailsService` | Per-tenant rate limit + token hard-stop + intent block | agent runtime |
| `TokenBudgetService` | Per-tenant monthly token cap | agent engine, terms drafting |

### Data ownership — per-tenant vs global

Of **104 entities, 97 are tenant-scoped** (carry `tenant_id`, protected by RLS). Only
**7 are global** — and none of them hold customer business data:

| Global entity | Why it's shared |
|---------------|-----------------|
| `Tenant` | the tenant registry itself (the root; queried by id/slug) |
| `AiProvider`, `AiModel` | the AI catalog (Anthropic, OpenAI, model list) — reference data |
| `Permission`, `Role` | RBAC templates |
| `ModuleCatalog` | the feature/module registry |
| `User` | login identity (a user can belong to multiple tenants) |

Operator metering tables (`tenant_usage_summary`, `tenant_request_usage_daily`,
`tenant_data_footprint`) are **computed rollups** — read-only from a tenant's side, written
only by leader-run jobs.

---

## Scaling the core

The core is designed to scale **horizontally where it counts**, and I'm honest about the
parts that don't yet.

```
        add instances ─┐                 ┌─ add instances
                       ▼                 ▼
              ┌──────────────┐   ┌──────────────┐
   nginx ───► │ api ×N       │   │ worker ×N    │  ← BullMQ cooperates
              │ stateless    │   │ 5 queues     │    automatically
              │ cluster mode │   │ fair-share   │
              └──────┬───────┘   └──────┬───────┘
                     └────────┬─────────┘
                              ▼
                   ┌────────────────────┐
                   │ Postgres  (1 host) │ ◄── main bottleneck
                   │ Redis     (1 host) │ ◄── queues/semaphores/metrics
                   └────────────────────┘
```

**Scales cleanly (horizontal):**
- **API** — fully **stateless**; each request binds a fresh tenant transaction, so nothing
  is held in-process. Runs in PM2 **cluster mode** with zero-downtime `wait_ready` reloads.
  Add instances → more throughput.
- **Worker** — a separate process on the **same Redis queues**. BullMQ coordinates
  automatically, so adding worker instances needs **no code change**. Per-tenant fairness
  lanes (`AiConcurrencyService`) mean one heavy tenant can't starve the rest.
- **Queues** — chat, background, eval, mail-intake, image-generation are independent, each
  with its own concurrency; a spike in one doesn't block the others.

**Natural bottlenecks (honest limits):**
- **Postgres is a single host** — no read replicas or sharding yet. High write concurrency
  or scan-heavy queries are the first ceiling. Clear next step: connection-pool tuning +
  read replicas.
- **Redis is a single instance** — fine at current load; a cluster would be the move under
  sustained high queue/semaphore churn.
- **Scheduled jobs are leader-only** (usage rollups, retention, alerts) — one instance runs
  them. Jobs are idempotent / time-windowed, so a missed cycle self-heals, but it's a
  known single-leader point.

The design deliberately keeps **state in Postgres and Redis, never in a process** — which
is exactly what lets the API and worker tiers scale out without sticky sessions or
in-memory coordination.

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
                  │ RLS · 104 ent.│
                  └───────────────┘   ┌──────────┐
                                      │ Redis 7  │ :3102 (queues/cache)
                                      └──────────┘
```

Postgres 16 and Redis 7 run in Docker on isolated host-local ports.

## Component breakdown

| Area | What's in it |
|------|--------------|
| `apps/api/src/modules` | 49 feature modules — `ai-agents`, `platform-ai`, `image-studio`, `onboarding`, `people`, `lead-intake`, `payments`, `invoices`, `tenant-settings`, `tenant-sso`, … |
| `apps/api/src/common` | Tenant context / RLS, crypto, queue plumbing |
| `apps/api/src/auth` + `rbac` | JWT (access/refresh), TOTP 2FA, OAuth, 6 default roles |
| `apps/api/src/entities` | 104 TypeORM entities |
| `apps/api/src/migrations` | 93 versioned schema migrations |
| `apps/web/src/app` | App Router — `(protected)`, `(public)`, `api/` route handlers + webhooks |
| `infra/` | Docker (Postgres 16 + Redis 7), PM2 ecosystem, nginx, monitoring |

## Data model highlights

104 entities, all tenant-scoped by RLS except global reporting tables:

- **Tenancy** — `tenants`, `tenant_settings`, `tenant_branding`, `tenant_sso_config`
- **Identity** — `users`, `user_roles`, `user_permissions`
- **AI infra** — `ai_provider`, `ai_model`, `tenant_ai_config`, `tenant_ai_token_budget`, `ai_request_log`
- **Usage / billing** — `ai_request_log` → nightly rollup → `tenant_usage_summary`, `tenant_request_usage_daily`, `invoice`, `payment`
- **CRM** — `people`, `contact_note`, `lead_intake_submission`, email/SMS/messenger threads

## AI integration

- **Providers:** Anthropic, OpenAI, Google Gemini (each supports tenant BYOK *and* a
  platform-pooled key), OpenAI-compatible endpoints for DeepSeek / Moonshot-Kimi via a
  base-URL override, and FAL.ai for image generation.
- `ModelRouterService` resolves a model in priority order (tenant BYOK → platform pooled
  → platform default) and enforces per-model concurrency + a dollar budget.
- **Fail-soft:** AI features propose, never block. A failed model call still lets the
  user's flow complete.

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
