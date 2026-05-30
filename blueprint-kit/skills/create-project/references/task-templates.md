# Task Templates

---

## `tasks/README.md` — PM Dashboard

````markdown
---
type: dashboard
---

# $PROJECT — Task Dashboard

## 🔴 Blocked (needs attention)
```dataview
TASK
FROM "tasks"
WHERE !completed AND contains(text, "⛔")
GROUP BY file.folder
SORT file.mtime DESC
```

## 🔼 High Priority — In Progress
```dataview
TASK
FROM "tasks"
WHERE !completed AND contains(text, "🔼") AND !contains(text, "⛔")
GROUP BY file.folder
```

## 📊 Progress by Service
```dataview
TABLE
  length(filter(file.tasks, (t) => t.completed)) AS "✅ Done",
  length(filter(file.tasks, (t) => !t.completed AND !contains(t.text, "⛔"))) AS "⏳ Todo",
  length(filter(file.tasks, (t) => contains(t.text, "⛔"))) AS "⛔ Blocked"
FROM "tasks"
WHERE file.name != "README" AND file.name != "backlog"
SORT file.folder ASC
```

## 🕐 Recently Completed
```dataview
TASK
FROM "tasks"
WHERE completed
SORT completion DESC
LIMIT 15
```

## 📋 All Open Tasks by Service
```dataview
TASK
FROM "tasks"
WHERE !completed AND !contains(text, "⛔")
GROUP BY file.folder
SORT file.mtime DESC
```

## ⏸️ Tasks Pending ADR Decisions
```dataview
TASK
FROM "tasks"
WHERE !completed AND contains(text, "⏸️")
GROUP BY file.folder
```

## ⚠️ Scope Creep — Needs Strategic Review
```dataview
TASK
FROM "tasks"
WHERE !completed AND contains(text, "⚠️")
GROUP BY file.folder
```
These tasks conflict with product.md "Out of scope".
Do NOT build until reviewed in next strategic-review session.

## 📝 Recent Meetings & Reports
```dataview
TABLE
  type AS "Type",
  file.mtime AS "Date"
FROM "meetings"
WHERE type AND file.name != "README"
SORT file.mtime DESC
LIMIT 10
```

## 🔄 Open Action Items from Meetings
```dataview
TASK
FROM "meetings"
WHERE !completed
GROUP BY file.link
SORT file.mtime DESC
```
````

---

## `tasks/backlog.md` — Unassigned Backlog

```markdown
---
type: backlog
updated: YYYY-MM-DD
---

# Backlog

Items not yet assigned to a module or session.
Move to the relevant service task file when a session picks them up.

## High Priority
- [ ] #task [description] 🔼

## Normal
- [ ] #task [description]

## Low Priority / Ideas
- [ ] #task [description] 🔽
```

---

## `tasks/[service]/_index.md` — Service Overview

```markdown
---
type: service-index
service: [backend|frontend|website|mobile]
updated: YYYY-MM-DD
---

# [Service] — Task Overview

## Module Status
```dataview
TABLE
  length(filter(file.tasks, (t) => t.completed)) AS "Done",
  length(filter(file.tasks, (t) => !t.completed)) AS "Remaining",
  file.mtime AS "Last Updated"
FROM "tasks/[service]"
WHERE file.name != "_index"
SORT file.mtime DESC
```

## Blocked Items
```dataview
TASK
FROM "tasks/[service]"
WHERE !completed AND contains(text, "⛔")
```

## Active Modules
- [[foundation]] — project scaffold, config, global infra
- [add as modules are created]

## Cross-service dependencies
[Note any dependencies this service has on others]
```

---

## `tasks/backend/foundation.md` — NestJS Backend Foundation

```markdown
---
module: backend
area: foundation
status: todo
session: 1
created: YYYY-MM-DD
serves: "infrastructure for all backend features"
out-of-scope: "no business logic in foundation session — see product.md"
---

# Backend — Foundation

> Session 1: NestJS scaffold, Keycloak JWT validation, OTel init, global config.
> Read first: CLAUDE.md + docs/architecture.md + ADR-001 + ADR-004

## Todo

### Project scaffold
- [ ] #task Init NestJS project with CLI (NestJS 11.x) 🔼
- [ ] #task Pin Node version: create .nvmrc with `24` (Node 24 LTS) 🔼
- [ ] #task Configure module structure: modules/, common/, config/, telemetry/ 🔼
- [ ] #task Set up ConfigService with env validation (zod or joi) 🔼
- [ ] #task .env.example with all required vars documented

### OpenTelemetry (do this early — touches main.ts)
- [ ] #task Install OTel packages: sdk-node, auto-instrumentations-node, exporters 🔼
- [ ] #task Create src/telemetry/tracing.ts — SDK init, import before NestJS bootstrap 🔼
- [ ] #task Configure OTLP exporter endpoint from env
- [ ] #task Verify traces appear in local Grafana Tempo after first HTTP request

### Keycloak auth
- [ ] #task Install Keycloak JWT validation library (e.g. jwks-rsa + passport-jwt) 🔼
- [ ] #task AuthGuard: validate Keycloak JWT signature + expiry 🔼
- [ ] #task Extract tenant_id and roles from JWT claims
- [ ] #task TenantGuard: enforce tenant_id on every route 🔼
- [ ] #task Apply AuthGuard + TenantGuard globally in AppModule

### Database
- [ ] #task Install Prisma, init schema 🔼
- [ ] #task Configure PostgreSQL connection via DATABASE_URL env
- [ ] #task First migration: baseline (empty, just to establish migrations table)
- [ ] #task Verify DB connection on app bootstrap

### Global infrastructure
- [ ] #task Global exception filter — standardized error format with traceId
- [ ] #task Global validation pipe (class-validator + class-transformer)
- [ ] #task CORS configuration (allow frontend + website origins from env)

### Docker / local dev
- [ ] #task Dockerfile (multi-stage: build + production)
- [ ] #task Verify docker-compose.local.yml starts PostgreSQL + Redis + Keycloak + OTel Collector
- [ ] #task Health endpoints: GET /health (liveness), GET /health/ready (DB + Redis check)
- [ ] #task Verify full local flow: docker up → npm run start:dev → /health returns 200

## Done

## Blocked

## Session Summaries
```

---

## `tasks/frontend/foundation.md` — Next.js Frontend Foundation

```markdown
---
module: frontend
area: foundation
status: todo
session: 1
created: YYYY-MM-DD
serves: "infrastructure for all frontend features"
out-of-scope: "no business UI in foundation session — see product.md"
---

# Frontend — Foundation

> Session 1: Next.js scaffold, Keycloak OIDC integration, API client, auth shell.
> Read first: CLAUDE.md + docs/architecture.md + ADR-001 + docs/api-contracts.md

## Todo

### Project scaffold
- [ ] #task Init Next.js 16 with app router + TypeScript 🔼
- [ ] #task Pin Node version: create .nvmrc with `24` (Node 24 LTS) 🔼
- [ ] #task Configure Tailwind CSS + shadcn/ui init 🔼
- [ ] #task Set up path aliases (@/components, @/lib, @/store)
- [ ] #task .env.example: KEYCLOAK_URL, KEYCLOAK_REALM, KEYCLOAK_CLIENT_ID, API_BASE_URL

### Keycloak auth (OIDC)
- [ ] #task Install and configure Auth.js v5 with Keycloak provider 🔼
- [ ] #task Set up auth route handler (app/api/auth/[...nextauth]/route.ts)
- [ ] #task Middleware: protect (dashboard) routes, redirect to Keycloak login
- [ ] #task Verify OIDC flow: access /dashboard → redirect to Keycloak → login → back to app
- [ ] #task Session contains: access_token, user.id, user.email, roles

### API client
- [ ] #task Axios instance with base URL from env 🔼
- [ ] #task Request interceptor: attach Bearer token from Auth.js v5 session
- [ ] #task Response interceptor: handle 401 → trigger Auth.js v5 signOut
- [ ] #task Type-safe wrapper functions (start with health check to verify)

### OTel (basic)
- [ ] #task Install @vercel/otel or equivalent for Next.js
- [ ] #task Instrument server components and route handlers
- [ ] #task Verify traces appear in local Grafana Tempo

### App shell
- [ ] #task (auth) route group: Keycloak callback page
- [ ] #task (dashboard) route group: authenticated layout with nav sidebar
- [ ] #task Zustand store for UI state (not auth — auth comes from Auth.js v5 session)

## Done

## Blocked

## Session Summaries
```

---

## `tasks/website/foundation.md` — Marketing Website Foundation

```markdown
---
module: website
area: foundation
status: todo
session: 1
created: YYYY-MM-DD
serves: "marketing presence + subscription signup pipeline"
out-of-scope: "no app features here — see product.md and website CLAUDE.md"
---

# Website — Foundation

> Session 1: Next.js marketing site scaffold, landing page, Stripe checkout.
> Read first: CLAUDE.md + docs/api-contracts.md

## Todo

### Project scaffold
- [ ] #task Init Next.js 16 with app router + TypeScript 🔼
- [ ] #task Pin Node version: create .nvmrc with `24` (Node 24 LTS) 🔼
- [ ] #task Configure Tailwind CSS
- [ ] #task .env.example: STRIPE_PUBLISHABLE_KEY, STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET, API_BASE_URL

### Pages
- [ ] #task Landing page / — hero, features, social proof, CTA to /pricing
- [ ] #task Pricing page /pricing — plan cards with Stripe Checkout trigger
- [ ] #task Success page /signup/success — post-checkout confirmation

### Stripe integration
- [ ] #task Install stripe SDK 🔼
- [ ] #task Server action or route handler: create Stripe Checkout session 🔼
- [ ] #task Webhook handler: POST /api/webhooks/stripe 🔼
- [ ] #task Verify Stripe webhook signature before processing
- [ ] #task On checkout.session.completed: POST to backend /api/tenants/activate
- [ ] #task Test with Stripe CLI: stripe listen --forward-to localhost:3002/api/webhooks/stripe

### Dev experience
- [ ] #task Verify full flow locally: click CTA → Stripe test checkout → webhook fires → backend called

## Done

## Blocked

## Session Summaries
```

---

## Session Summary format

Append to the bottom of the task file at end of every session:

```markdown
## Session [N] Summary — YYYY-MM-DD

**Completed**
- [what got done]

**Blocked**
- ⛔ [what] — [reason] → [who/what unblocks it]

**Discovered (new tasks added to this file)**
- [task added]

**Decisions made**
- [decision and brief rationale]

**Next session**
Read: [files to read]
Start with: [first task to pick up]
```

---

## Task priority / status conventions

```
Priority markers (in task text):
  🔼  high priority — do this session
  🔽  low priority — do when nothing else pending
  ⛔  blocked — always followed by short reason
  (none) = normal priority

Status:
  - [ ]  open
  - [x]  done (code committed)

Frontmatter status values:
  todo / in-progress / done / blocked

Cross-service reference:
  - [ ] #task [description] ⛔ waiting on → backend/foundation (docker-compose)

Key prefix reminder (for Redis tasks):
  [project]:[service]:[purpose]:[id]
  vela:backend:session:abc123
  vela:backend:ratelimit:ip:1.2.3.4
```
