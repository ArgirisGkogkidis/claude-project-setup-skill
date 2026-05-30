# Doc Templates

---

## `docs/index.md` — Vault home

```markdown
# $PROJECT Docs

## Core
- [[architecture]] — Stack, services, tenancy model, environments
- [[api-contracts]] — Endpoints, versioning policy, error format
- [[deployment]] — k3s cluster, ArgoCD flow, environments, rollback
- [[local-development]] — Running everything locally

## Decisions (ADRs)
- [[decisions/ADR-001-authentication]] — Auth provider, Keycloak config approach
- [[decisions/ADR-002-service-boundaries]] — What lives where and why
- [[decisions/ADR-003-deployment]] — k3s HA cluster, CI/CD, GitOps
- [[decisions/ADR-004-observability]] — OTel, Grafana stack, alerting
- [[decisions/ADR-005-shared-infrastructure]] — Redis, PostgreSQL sharing model

## CLAUDE.md references (subproject sessions)
- [[claude-refs/backend]]
- [[claude-refs/frontend]]
- [[claude-refs/mobile]]    ← remove if not applicable
- [[claude-refs/website]]   ← remove if not applicable

## Tasks
- [[tasks/README]] — PM dashboard

## Meetings
[linked as created]
```

---

## `docs/architecture.md`

```markdown
# Architecture — $PROJECT

## Overview
[2-3 sentences: what the system does, who uses it, core data model]

## Services
| Service | Repo | Purpose |
|---------|------|---------|
| Backend API | $PROJECT-backend | NestJS REST API, all business logic |
| Web app | $PROJECT-frontend | Next.js 16 authenticated dashboard |
| Mobile app | $PROJECT-mobile | React Native iOS + Android |
| Website | $PROJECT-website | Marketing site + Stripe subscription |

## Auth
- Keycloak handles all auth: login, logout, registration, SSO, token issuance
- Services validate Keycloak-issued JWTs — they never issue their own tokens
- User management (create, disable, roles) done via Keycloak admin, not app code
- See ADR-001 for full auth decision and Keycloak configuration approach

## Tenancy model
- Every resource carries tenant_id
- Tenant resolved from Keycloak JWT claim
- All DB queries scoped to tenant_id at service layer
- See ADR-002 for service boundary decisions

## Environments
| Environment | How to run | Notes |
|-------------|-----------|-------|
| Local | docker-compose | See local-development.md |
| Staging | k3s cluster, auto-deploy on `staging` branch | |
| Production | k3s cluster, auto-deploy on `main` branch | |

## Infrastructure
- Orchestration: k3s (3 masters, 2 workers) — HA, no single point of failure
- Reverse proxy: Traefik (TLS termination, routing, middleware)
- GitOps: ArgoCD watches $PROJECT-setup/infra/k8s/ for manifest changes
- CI/CD: Bitbucket Pipelines with self-hosted external runner
- Observability: OpenTelemetry → OTel Collector → Grafana / Prometheus / Loki / Tempo
- Shared services: PostgreSQL (per-project DB), Redis (shared, key prefix isolation)

## Version pinning policy
Pin all runtimes and frameworks to current LTS / Active maintenance versions.
Do NOT use "latest" tags in production. Track these explicitly:

| Component | Version | Notes | Next review |
|-----------|---------|-------|-------------|
| Node.js | 24.x LTS (Krypton) | Active LTS until April 2028; Node 26 enters LTS October 2026 | Oct 2026 |
| Next.js | 16.x | Active LTS since Oct 2025; v15 in Maintenance LTS until Oct 2026 | Oct 2026 |
| NestJS | 11.x | v12 with ESM transition expected Q3 2026 | Q3 2026 |
| React | 19.x | Pinned by Next.js 16 | with Next.js |
| TypeScript | 5.6+ | Compatible with Next 16 + Nest 11 | as needed |
| Keycloak | 26.x | Native OTel support in 26.5+; latest patches contain CVE fixes | rolling minor |
| Prisma | 6.x | Stable | rolling minor |
| OpenTelemetry JS SDK | 1.x | Stable API | rolling minor |
| Auth.js (next-auth) | v5 | Renamed from next-auth; v4 still works but deprecated | as needed |
| k3s | 1.31+ | Aligned with upstream Kubernetes | k8s release cadence |

When upgrading: open a session in $PROJECT-setup, update this table, write a session
report in meetings/ if the upgrade involves breaking changes. Update .nvmrc in each
service repo when Node version changes.

## API versioning policy
Versioning is a conscious decision — not automatic.
During active development: no versioning, breaking changes are acceptable.
Versioning trigger: explicit team decision when declared production-ready with live clients.
See ADR discussion in api-contracts.md.
```

---

## `docs/api-contracts.md`

```markdown
# API Contracts — $PROJECT

## Base conventions
- Base URL: `https://api.$PROJECT.com/api/` (no version prefix during development)
- Auth header: `Authorization: Bearer <keycloak_access_token>`
- Tenant resolved from JWT claim — never passed as header or param
- All timestamps: ISO 8601 UTC
- All IDs: UUID v4
- Pagination: `?page=1&limit=20` → `{ data: [], meta: { total, page, limit } }`

## API versioning policy
**Currently: no versioning.**
Versioning (e.g. /api/v1/) is introduced only when:
  - The team explicitly declares the API production-ready
  - There are real external clients depending on the contract
  - A breaking change is required after that declaration
Do not add a version prefix without this explicit decision.
When versioning is adopted, document it as an ADR update.

## Error format
```json
{
  "statusCode": 400,
  "error": "Bad Request",
  "message": "Validation failed",
  "details": [{ "field": "email", "message": "must be valid email" }],
  "traceId": "abc123"
}
```
Note: traceId included in all error responses for OTel correlation.

## Endpoints
[Fill in as implemented — one section per module]

### Health
| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | /health | None | Liveness check |
| GET | /health/ready | None | Readiness check (DB + Redis) |

### Users
[Add as implemented]

### Tenants
[Add as implemented]
```

---

## `docs/decisions/ADR-001-authentication.md`

```markdown
# ADR-001: Authentication Approach

## Status
DRAFT — discuss before implementing

## Date
[YYYY-MM-DD]

## Questions to settle
- Keycloak realm structure: one realm for all tenants, or per-tenant realms?
- SSO providers needed at launch: Google? GitHub? Enterprise SAML?
- Token lifetime requirements: how long should sessions last?
- How do we handle Keycloak being down? Graceful degradation or hard fail?
- Keycloak admin: who manages realm config? Script-driven or manual UI?
- Local dev: shared dev Keycloak instance or local Keycloak per developer?

## Context
Multi-tenant SaaS. We want to delegate auth entirely to Keycloak:
- Users never enter passwords into our app UI
- SSO providers added via Keycloak config, no backend code changes
- Roles and groups managed in Keycloak, exposed as JWT claims

## Decision
[To be filled after discussion]

## Rationale
[To be filled after discussion]

## Consequences
[To be filled after discussion]

## Implementation notes
[To be filled after discussion — Keycloak realm setup, JWT claim mapping, etc.]
```

---

## `docs/decisions/ADR-002-service-boundaries.md`

```markdown
# ADR-002: Service Boundaries

## Status
DRAFT — discuss before finalising

## Date
[YYYY-MM-DD]

## Questions to settle
- Does the backend API serve all clients (web, mobile, website)?
- Any services that need separate deployment cadences?
- Shared code between frontend services — worth a package, or copy-paste acceptable?
- BFF (Backend for Frontend) layer needed for mobile, or same API as web?
- Where does Stripe webhook handling live — website or backend?

## Context
[Describe the current state of services and what prompted this decision]

## Decision
[To be filled after discussion]

## Rationale
[To be filled after discussion]

## Consequences
[To be filled after discussion]
```

---

## `docs/decisions/ADR-003-deployment.md`

```markdown
# ADR-003: Deployment Approach

## Status
DRAFT — discuss before finalising

## Date
[YYYY-MM-DD]

## Current state
- k3s cluster: 3 masters, 2 workers (HA, already provisioned)
- CI/CD: Bitbucket Pipelines with self-hosted external runner (already in use)
- GitOps tool: ArgoCD (to be confirmed or already running?)

## Questions to settle
- ArgoCD: already installed on cluster, or needs setup?
- Namespace strategy: one namespace per service, or per environment?
- Ingress: Traefik already configured? Which version?
- TLS: cert-manager + Let's Encrypt, or manual certs?
- Image registry: where do built images go? (Bitbucket registry, self-hosted, GHCR?)
- Rollback strategy: revert manifest commit, or ArgoCD rollback UI?
- Staging: separate namespace on same cluster, or separate cluster?
- Secrets management: k8s Secrets, Sealed Secrets, Vault, or env files?

## Decision
[To be filled after discussion]

## Rationale
[To be filled after discussion]

## Consequences
[To be filled after discussion]

## CI/CD flow (once decided)
[Describe: push → Bitbucket runner → build image → push to registry
→ update manifest in $PROJECT-setup → ArgoCD syncs → deployed]
```

---

## `docs/decisions/ADR-004-observability.md`

```markdown
# ADR-004: Observability Approach

## Status
DRAFT — discuss before implementing

## Date
[YYYY-MM-DD]

## Target stack
Grafana / Prometheus / Loki / Tempo via OpenTelemetry

## Questions to settle
- OTel Collector: DaemonSet (one per node) or sidecar (one per pod)?
- Grafana/Prometheus/Loki/Tempo: already running on cluster, or needs setup?
- Alerting: Grafana alerting, Alertmanager, or PagerDuty/similar?
- Log retention: how long to keep logs in Loki?
- Trace sampling: 100% in staging, what % in production?
- Which operations get custom spans beyond auto-instrumentation?
- Dashboards: build from scratch or use community dashboards?
- Error tracking: OTel only, or also Sentry?

## Context
All services will be instrumented with OpenTelemetry SDK from the start.
Auto-instrumentation covers HTTP, DB (Prisma), Redis, NestJS internals.
The goal: when a bug is reported, trace the exact request, see correlated logs,
identify the failing span, all in one Grafana view.

Note: Keycloak 26.5+ has native OpenTelemetry support for metrics and logs.
This means our auth provider participates in the same observability stack — no
separate monitoring for Keycloak needed.

## Signal routing
- Traces → Tempo (via OTel Collector OTLP endpoint)
- Metrics → Prometheus (via OTel Collector Prometheus exporter)
- Logs → Loki (structured JSON logs with traceId/spanId fields)
- Unified view → Grafana (datasources: Tempo, Prometheus, Loki)
- Keycloak: configure OTEL_EXPORTER_OTLP_ENDPOINT env, signals flow to same collector

## Decision
[To be filled after discussion]

## Implementation notes (to fill after decision)

### NestJS OTel init (skeleton)
```typescript
// src/telemetry/tracing.ts — imported in main.ts before anything else
import { NodeSDK } from '@opentelemetry/sdk-node'
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node'
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-grpc'
import { OTLPMetricExporter } from '@opentelemetry/exporter-metrics-otlp-grpc'
import { PeriodicExportingMetricReader } from '@opentelemetry/sdk-metrics'

export const sdk = new NodeSDK({
  serviceName: process.env.OTEL_SERVICE_NAME,
  traceExporter: new OTLPTraceExporter({
    url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT
  }),
  metricReader: new PeriodicExportingMetricReader({
    exporter: new OTLPMetricExporter()
  }),
  instrumentations: [getNodeAutoInstrumentations()]
})
```

### Error correlation pattern
All error responses include traceId:
```json
{ "error": "...", "traceId": "abc123" }
```
User reports error → support pastes traceId into Tempo → full trace + correlated logs.
```

---

## `docs/decisions/ADR-005-shared-infrastructure.md`

```markdown
# ADR-005: Shared Infrastructure (Redis, PostgreSQL)

## Status
DRAFT — discuss before finalising

## Date
[YYYY-MM-DD]

## Questions to settle
- PostgreSQL: one shared instance with per-project databases, or per-project instances?
- Redis: one shared cluster with key prefix isolation, or per-project instances?
- Connection pooling: PgBouncer in front of PostgreSQL?
- Redis eviction policy: per-project needs different policies?
- Backup strategy: how often, where stored, how tested?
- Who owns the shared infra namespace in k3s?

## Context
Running multiple projects on the same k3s cluster.
Sharing infrastructure reduces operational overhead but requires discipline.

## Proposed defaults (discuss and confirm)

### PostgreSQL
- One PostgreSQL StatefulSet in `infra` namespace
- Per-project database: `vela_production`, `jewelerp_production`
- Per-project user with access only to their database
- Migrations run per-project, never cross-database

### Redis
- One Redis StatefulSet in `infra` namespace
- Key prefix convention enforced by application code:
  `[project]:[service]:[purpose]:[identifier]`
  Example: `vela:backend:session:abc123`
  Example: `jewelerp:backend:cache:product:xyz`
- No Redis DB number separation (numbers are too fragile as projects scale)
- Each service connects with the same Redis URL, uses its prefix

## Decision
[To be filled after discussion]

## Rationale
[To be filled after discussion]

## Consequences
[To be filled after discussion]
```

---

## `docs/local-development.md`

```markdown
# Local Development — $PROJECT

## Prerequisites
- Docker + Docker Compose
- Node.js 24.x LTS (use .nvmrc to pin)
- [Other tools]

## Start backing services

```bash
cd $PROJECT-setup
docker-compose -f infra/docker/docker-compose.local.yml up -d
```

Starts: PostgreSQL, Redis, Keycloak (dev realm pre-configured), OTel Collector

## Keycloak local setup
- URL: http://localhost:8080
- Admin: admin / admin (local only)
- Dev realm: $PROJECT-dev (pre-configured via realm export in infra/keycloak/)
- Test users: see infra/keycloak/README.md

## Start individual services

```bash
# Backend
cd $PROJECT-backend
cp .env.example .env.local   # fill in values
npm install
npm run start:dev            # :3000

# Frontend
cd $PROJECT-frontend
cp .env.example .env.local
npm install
npm run dev                  # :3001

# Website
cd $PROJECT-website
cp .env.example .env.local
npm install
npm run dev                  # :3002
```

## Environment variables
Each service has `.env.example`. Copy to `.env.local`, fill in.
Never commit `.env.local`.
Keycloak URLs in local .env always point to http://localhost:8080.

## Observability locally
OTel Collector runs in docker-compose and accepts OTLP on :4317 (gRPC) / :4318 (HTTP).
Grafana available at http://localhost:3100 (admin/admin).
Traces, metrics, logs available immediately from local service runs.

## Useful scripts

```bash
# Reset and seed database
bash $PROJECT-setup/scripts/db/reset-and-seed.sh

# Export Keycloak realm config (after making changes in local Keycloak UI)
bash $PROJECT-setup/scripts/dev/export-keycloak-realm.sh

# Run backend integration tests
cd $PROJECT-backend && npm run test:e2e
```
```

---

## `docs/session-protocol.md` — Single source of truth for session conduct

```markdown
# Session Protocol

This is the single source of truth for how Claude Code sessions should operate.
Every subproject CLAUDE.md references this file rather than duplicating the rules.

---

## Session start
1. **Read docs/product.md FIRST** — re-anchor on what we're building and for whom
2. Read the subproject CLAUDE.md (you're already there)
3. Read the task file for the module being worked on
   - tasks/[service]/[module].md, or
   - tasks/[service]/_index.md if starting fresh
4. Check tasks/backlog.md for items that might be relevant
5. Read any ADRs referenced by the task file
6. **Scope check: does the work in this task file still align with product.md "Out of scope"?**
   If unclear, create a scope-concern entry before starting. Do not silently push past.
7. Begin work — do not ask for confirmation

## During session
- Mark tasks complete inline as code is committed: [ ] → [x]
- Add newly discovered tasks immediately — never defer
- Mark blockers: ⛔ followed by short reason
- Tasks depending on an unsettled ADR: ⏸️ pending decision → ADR-X
- **Tasks that conflict with product.md "Out of scope": ⚠️ scope-creep — see product.md**
  (do NOT build, surface in scope-concern meeting note)
- Add inline notes/decisions as blockquotes under the relevant task
- If something contradicts current docs, flag it — don't silently work around

## Session end
Append a session summary to the bottom of the task file:

  ## Session [N] Summary — YYYY-MM-DD
  
  **Completed**
  - [what got done]
  
  **Blocked**
  - ⛔ [what] — [reason] → [who/what unblocks it]
  
  **Discovered (added to this file)**
  - [task added]
  
  **Decisions made**
  - [decision and rationale]
  
  **Next session**
  Read: [files to read]
  Start with: [first task to pick up]

## Session report (only when significant)

Create a meeting note at docs/meetings/YYYY-MM-DD-[service]-[topic].md
ONLY when this session produced one of:
  - A discovery that affects another service
  - A decision that contradicts an existing ADR
  - A blocker requiring cross-service coordination
  - **A scope concern — task or feature conflicts with product.md**
    (use scope-concern template, surface to next strategic-review)

Routine sessions don't need a meeting note — the task summary is enough.

Use the appropriate template in docs/meetings/.templates/.

## Hard rules
- Never mark a task complete unless the code is committed
- Never delete tasks — mark [x] or ⛔
- Cross-service dependencies: note as → [service/module]
- Never silently bypass an unsettled ADR — flag it, get it decided
- Sessions never update ADRs directly — flag drift via session reports,
  let the planning session reconcile during the review cycle

## Task format reference

```
- [ ] #task Description                ← normal priority
- [ ] #task Description 🔼             ← high priority
- [ ] #task Description 🔽             ← low priority
- [ ] #task Description ⛔ reason      ← blocked
- [ ] #task Description ⏸️ pending decision → ADR-X
- [ ] #task Description ⚠️ scope-creep — see product.md
- [x] #task Description ✅ YYYY-MM-DD  ← done
```

---

## Planning session orchestration (Opus or higher)

The planning session in `project-setup/` runs on Opus and orchestrates the
workflow. Instead of opening multiple terminals for parallel service work,
the planning session spawns subagents using Claude Code's Task tool.

### When to spawn subagents
- Multiple modules can be worked on in parallel (no cross-dependencies)
- The work is well-specified in task files (Claude doesn't need to ask follow-ups)
- The task is implementation, not deep architecture decisions
- Each module fits within one focused subagent context

### When NOT to spawn subagents
- Cross-cutting work where one decision affects multiple services
  (do this in a planning session, not parallel subagents)
- Migration from messy state — subagents need clean task files to follow
- First session of a new module if foundations aren't set
- When you need interactive feedback during the work

### Spawning pattern
The planning session creates Task subagents with:
- Model: sonnet by default (much cheaper, handles implementation well)
- Working directory: the relevant service repo
- Prompt structure:

  Read in this order:
    1. ../project-setup/docs/product.md
    2. ./CLAUDE.md
    3. ../project-setup/tasks/[service]/[module].md

  Then implement the tasks in that file.
  Update task status as you work ([ ] → [x]).
  Add discovered tasks immediately.
  Mark blockers ⛔ with reason.
  At end: append session summary, commit all changes.
  If significant discovery: create docs/meetings/YYYY-MM-DD-[service]-[topic].md
  Return a brief summary when complete.

### Master session orchestration loop
1. Read tasks/README.md dashboard — see current state
2. Read meetings/ for any new session reports since last planning session
3. Decide next batch — what can run in parallel?
4. Spawn subagents in parallel
5. While they work: review ADRs, plan further out, update product.md if needed
6. When subagents complete: read their summaries, update planning
7. Decide next batch — loop

### Cost discipline
- Opus master: planning, architecture, reviews — ~30-60 minutes per session
- Sonnet subagents: implementation — multiple per master session, each scoped
- Haiku subagents: trivial work (file moves, simple refactors, formatting)
- Single terminal, single master session, multiple workers — no terminal sprawl
```

---

## `docs/review-cycle.md` — Macro feedback loop log

```markdown
# Review Cycle Log

## Purpose
Periodic reconciliation between docs (ADRs, architecture) and reality (what was
actually built and decided in sessions).

Frequency: every milestone or every 2 weeks during active development.

## How a review cycle runs
A planning session reads:
1. All session reports in meetings/ since the last entry below
2. All "Session Summary" sections in tasks/[service]/*.md since the last review
3. Current ADRs

Then updates:
- ADRs that no longer reflect reality
- architecture.md if the system shape changed
- api-contracts.md if endpoints diverged from contract

And appends an entry below.

---

## YYYY-MM-DD — Review N

**Period reviewed:** [start date] to [end date]

**Inputs reviewed:**
- meetings/[file].md
- meetings/[file].md
- tasks/backend/auth.md (sessions 1-3)
- tasks/frontend/foundation.md (session 1)

**Drift found:**
- [ADR or doc] — [what no longer matches]

**Updated:**
- [ ] ADR-X — [what changed]
- [ ] architecture.md — [what changed]
- [ ] api-contracts.md — [what changed]

**Confirmed accurate (no change needed):**
- ADR-Y, ADR-Z

**New ADRs needed:**
- ADR-N: [topic discovered repeatedly in sessions, needs its own decision]

**Next review:** [date or milestone]
```

---

## `docs/meetings/README.md` — Meetings folder guide

```markdown
# Meetings & Reports

This folder holds four kinds of entries. Each has a template in `.templates/`.

## Four entry types

### 1. Session reports (`session-report.md` template)
Created at end of a session ONLY when:
  - Discovery affects another service
  - Decision contradicts existing ADR
  - Blocker requires cross-service coordination

Filename: `YYYY-MM-DD-[service]-[topic].md`

### 2. Architecture discussions (`architecture-discussion.md` template)
Created during planning sessions when working through a problem.
The transcript becomes the meeting note for future reference.

Filename: `YYYY-MM-DD-discussion-[topic].md`

### 3. External meetings (`external-meeting.md` template)
Clients, future team members, stakeholders, vendors.

Filename: `YYYY-MM-DD-external-[who]-[topic].md`

### 4. Scope concerns (`scope-concern.md` template)
Created when a session encounters a task/feature that conflicts with
docs/product.md "Out of scope" section.
Surfaces to the next strategic-review (see docs/strategic-review.md).

Filename: `YYYY-MM-DD-scope-[brief-topic].md`

## What NOT to put here
- Routine session summaries (those go in task files)
- Implementation details (those go in code or task files)
- Open ADR discussions (those belong in the ADR itself)
- Product description (that belongs in product.md)

## Discovery
Dataview queries in tasks/README.md surface recent meetings, open action items,
and scope concerns awaiting strategic review.
```

---

## `docs/meetings/.templates/session-report.md`

```markdown
---
type: session-report
date: YYYY-MM-DD
service: [backend|frontend|website|mobile]
session: [service]/[module] session N
affects: [list of services]
related-adr: ADR-X
---

# Session Report — [topic]

## What happened
[1-2 sentences: what was being implemented]

## The discovery
[What surfaced that wasn't expected, or what decision changed]

## Why it matters
[What other services or decisions are affected, and how]

## Action items
- [ ] #task [item] → [where it lands]
- [ ] #task [item] → [where it lands]

## Links
- Task file: [[tasks/[service]/[module]]]
- Related ADR: [[decisions/ADR-X-...]]
- Code commit: [hash or short ref]
```

---

## `docs/meetings/.templates/architecture-discussion.md`

```markdown
---
type: architecture-discussion
date: YYYY-MM-DD
participants: [solo / with-team-member-names]
topic: [brief]
outcome: [ADR updated / new ADR / parking lot]
---

# Discussion — [topic]

## Question
[What was being decided]

## Options considered

### Option A — [name]
- Pros:
- Cons:

### Option B — [name]
- Pros:
- Cons:

## Decision
[What was decided and the reasoning]

## Open questions deferred
- [Things we explicitly chose not to decide yet]

## Action items
- [ ] #task Update ADR-X with this decision
- [ ] #task [follow-up]

## Links
- ADR: [[decisions/ADR-X-...]]
```

---

## `docs/meetings/.templates/external-meeting.md`

```markdown
---
type: external-meeting
date: YYYY-MM-DD
with: [name or company]
topic: [brief]
follow-up-required: yes/no
---

# Meeting — [with whom] — [topic]

## Context
[Why this meeting happened]

## Discussed
[Key points in roughly the order they came up]

## Decisions made
- [by whom: what]

## Commitments
- We will: [...]
- They will: [...]

## Action items
- [ ] #task [what] — due: [date if any]

## Open questions / parking lot
- [Things raised but not resolved]

## Next contact
[When and how, if scheduled]
```

---

## `docs/product.md` — Product description and scope anchor

**This is the most-read document in the project.** Every session at every level
should re-anchor on this before doing technical work. It prevents the most common
failure mode of agent-driven development: building technically excellent things
that aren't what the product needs.

Populate from Phase 0 Group B answers. Do NOT leave this as a blank template.

```markdown
---
type: product
last-updated: YYYY-MM-DD
stage: [pre-launch | launched | scaling | pivot]
---

# Product — $PROJECT

## What it is
[2-3 paragraphs describing the product clearly. No jargon. A new hire should
understand what we're building from these paragraphs alone.]

## Primary user
[Who specifically uses this and what they do today without it.
Be specific — "small business owners" is too vague. Try:
"Greek nail salon owners with 1-5 staff who currently manage appointments
via paper notebooks and Viber messages."]

## Problem being solved
[The pain points this product addresses, ideally in users' own words.
What does their day look like today, what's broken about it, what would
"fixed" feel like.]

## Value proposition
[Why this is worth paying for / using.
One sentence each:
- For users: [what they get]
- For us: [why we're building it / business case]]

## Success criteria
[How we know we've built the right thing — measurable if possible.
Examples:
- 10 paying customers within 3 months of launch
- Salon owners spend <10 min/day on the app vs 1hr on current process
- Net Promoter Score above 30 after 6 months]

## Out of scope (the scope anchor)
[CRITICAL section. What this product explicitly is NOT, and what we will NOT build.
This is what sessions check against when they wonder "should I add X?"
Be specific — vague exclusions don't anchor anything.

Examples:
- NOT a full accounting system — basic revenue reporting only, no tax filing
- NOT a marketplace — single-tenant per salon, no multi-vendor
- NOT a CRM — no marketing automation, email campaigns, or customer segmentation
- NOT a multi-language app at launch — Greek only, English in v2
- NOT integrating with external booking platforms in v1 (Treatwell, Booksy etc.)]

## Business model
[How it makes money / sustains itself.
- Pricing tiers and what's in each
- Revenue assumptions
- Cost structure]

## Current stage
[Pre-launch / launched / scaling — and what milestone we're working toward.
Example: "Pre-launch. First customer in 6 weeks. Focus: appointment booking,
client profile, daily revenue. Everything else parked until first customer
validated."]

## Anti-goals
[Things we explicitly want to AVOID being:
- "Another bloated SaaS with 100 features users don't use"
- "An app that requires training to use"
- "A product that locks customer data in"
Anti-goals shape decisions when scope is ambiguous.]

## How to use this document
- Read at start of EVERY session, before technical docs
- If a task seems valuable but conflicts with "Out of scope" — flag it ⚠️ scope-creep
  and surface in next planning session, do NOT build it
- This document changes only via strategic-review process (see strategic-review.md)
- Never edit "Out of scope" without a strategic-review entry justifying the change
```

---

## `docs/strategic-review.md` — Quarterly scope review log

```markdown
# Strategic Review Log

## Purpose
The 4th feedback loop: macro product scope reconciliation.
Frequency: every quarter or major milestone.

While review-cycle.md asks "do our docs still match what we built?",
strategic-review.md asks "did we build the right product?"

## How a strategic review runs
A planning session reads:
1. Current docs/product.md
2. All session reports + scope-concern entries in meetings/ since last review
3. The growing backlog — what patterns of requests keep coming up?
4. All ADRs accumulated since last strategic review

Then asks the hard questions:
- Are we still building the product we set out to build?
- Has the user's problem changed since we started?
- Are tasks/features we keep deferring telling us something?
- Should anything currently in scope move to "Out of scope"?
- Should anything currently out of scope move in (deliberate pivot)?

Three valid outcomes:
- **Stay the course** — product.md still accurate, no change
- **Refine** — small product.md edits (target user sharpened, success criteria updated)
- **Pivot** — deliberate scope change with explicit rationale logged below

Never silently change product.md. Every change requires an entry here.

---

## YYYY-MM-DD — Strategic Review N

**Period reviewed:** [start date] to [end date]
**Quarter/milestone:** [Q3 2026 / Pre-launch / Post-first-customer / etc.]

**Inputs reviewed:**
- product.md (last updated: YYYY-MM-DD)
- meetings/ scope-concern entries since last review: [N entries]
- meetings/ session reports since last review: [N entries]
- Backlog growth: [N items added, N items completed, patterns observed]

**Pattern observations:**
- [What keeps coming up that wasn't anticipated?]
- [What scope items keep getting deferred?]
- [What out-of-scope items keep being requested?]

**Outcome:** [Stay the course | Refine | Pivot]

**Changes to product.md:**
- [What was added / removed / changed, with rationale]
OR
- No changes — product.md still accurately describes what we're building

**Reasoning:**
[2-3 paragraphs explaining the decision.
If pivoting: what changed in our understanding, why now, what's the risk.
If staying the course: what data validates the original direction.]

**Action items:**
- [ ] #task Update product.md sections X, Y, Z
- [ ] #task Communicate change to all task files (add notes)
- [ ] #task Update affected ADRs

**Next strategic review:** [date or milestone]
```

---

## `docs/meetings/.templates/scope-concern.md`

```markdown
---
type: scope-concern
date: YYYY-MM-DD
service: [where this came up]
session: [task file reference]
related-product-section: [Out of scope / Primary user / etc.]
---

# Scope Concern — [brief topic]

## What was being worked on
[Context — which session, which task]

## The scope concern
[What conflict with product.md was noticed.
Examples:
- This task seems to require building [X] which is in "Out of scope"
- User feedback during dev suggests our "Primary user" definition is wrong
- A core feature we built doesn't seem to serve any defined "Success criteria"
- We keep deferring [Y] which suggests it's actually out of scope]

## Why it matters
[What's at risk if we don't decide:
- Scope creep that wastes weeks of dev
- Building features no one needs
- Drift away from what users actually want]

## Options
- [ ] Accept the work as in-scope (requires product.md update via strategic-review)
- [ ] Reject the work as out-of-scope (add to "Out of scope" list)
- [ ] Defer to next strategic-review (mark task ⚠️ scope-creep, park)

## Links
- Task file: [[tasks/[service]/[module]]]
- Product doc: [[product]]
```
