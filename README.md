# Premium Zone

A multi-tenant, AI-powered automation SaaS. Businesses sign up, get a fully isolated
workspace, and use built-in AI to automate everyday work — image generation and editing,
auto-filled onboarding, "draft-for-me" copy, and a conversational setup guide.

**Live:** https://premiumzone.com.au

---

## What it does

- **Self-service signup** → each customer gets an isolated tenant workspace
- **AI at every step** — auto-fill, draft copy, brand-copy generation, chat guide
- **Image studio** — generate and edit images from a chat-style interface
- **Metered AI usage** — per-customer usage tracking, caps, and alerts
- **Admin controls** — per-customer key modes, usage monitoring, provisioning

## How it's built

| Layer | Tech |
|-------|------|
| Frontend | Next.js 15 (App Router) |
| API | NestJS (PM2 cluster) |
| Database | PostgreSQL 16 with Row-Level Security for tenant isolation |
| Queue / cache | Redis + BullMQ async workers |
| AI | Image + language models wired into product flows |

## Engineering notes

- **True multi-tenancy via Postgres RLS** — the app connects as a non-superuser, so
  every query is automatically scoped to its tenant at the database level, not just in
  application code. One customer can never see another's data.
- **Async by default** — heavy AI work runs on BullMQ workers, keeping the API fast.
- **Fail-soft AI** — AI features propose, never block; if a model call fails the user
  flow still completes.

---

*Built and operated solo, end to end — data model, backend, frontend, and infra.*
