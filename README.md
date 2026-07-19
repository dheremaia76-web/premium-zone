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

### What this defends against

| Threat | Control |
|--------|---------|
| One tenant reading another's data | RLS + non-superuser role + shared transaction wrapper |
| SQL injection → cross-tenant leak | Bound-parameter tenant context, no interpolated SQL |
| API-key leakage | Encrypted at rest, never logged, never returned |
| Privilege escalation to operator tools | Controller-entry RBAC guards |
| Runaway AI cost / abuse | Per-model concurrency + dollar-budget enforcement, full audit log |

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
