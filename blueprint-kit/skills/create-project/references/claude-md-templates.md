# CLAUDE.md Templates

---

## Root / Setup repo (`$PROJECT-setup/CLAUDE.md`)

```markdown
# $PROJECT — Global Context

## What this is
[One sentence: what the product does and who it's for]
**Full product description, target users, and scope: see docs/product.md (read this FIRST)**

## Services
- Backend API: ../PROJECT-backend/
- Web app: ../PROJECT-frontend/
- Mobile app: ../PROJECT-mobile/           ← remove if not applicable
- Marketing site: ../PROJECT-website/      ← remove if not applicable

## Stack
- Backend: [NestJS], PostgreSQL, Prisma, Redis (shared cluster)
- Frontend: [Next.js 16], Tailwind, shadcn/ui, TanStack Query, Zustand
- Mobile: [React Native]                   ← remove if not applicable
- Website: [Next.js 16], Stripe            ← remove if not applicable
- Auth: Keycloak (SSO provider, manages users and sessions)
- Infra: k3s (3 masters, 2 workers), ArgoCD, Traefik
- Observability: OpenTelemetry → OTel Collector → Grafana / Prometheus / Loki / Tempo
- CI/CD: Bitbucket Pipelines with self-hosted external runner

## Read order (every session, every time)
1. **docs/product.md** — what we're building, for whom, scope/out-of-scope
2. Architecture: ./docs/architecture.md
3. Relevant ADRs for the task at hand

## Key documents — read before making any decision
- Product description + scope: ./docs/product.md (ALWAYS FIRST)
- Architecture: ./docs/architecture.md
- Auth: ./docs/decisions/ADR-001-authentication.md
- Service boundaries: ./docs/decisions/ADR-002-service-boundaries.md
- Deployment: ./docs/decisions/ADR-003-deployment.md
- Observability: ./docs/decisions/ADR-004-observability.md
- Shared infrastructure: ./docs/decisions/ADR-005-shared-infrastructure.md
- API contracts: ./docs/api-contracts.md

## Cross-cutting rules
- **Every task is checked against docs/product.md "Out of scope" before being built**
- Tenant isolation is non-negotiable — every DB query scoped to tenant_id
- Auth is handled by Keycloak — the app never manages passwords or sessions directly
- All API contracts defined in docs/api-contracts.md before implementation
- All architectural decisions logged as ADRs in docs/decisions/
- API versioning is NOT automatic — see ADR discussion before bumping version
- Never hardcode environment-specific values — use ConfigService
- All services instrumented with OpenTelemetry — see ADR-004
- Redis key prefix convention: [project]:[service]:[purpose]:[id]

## Shared infrastructure (k3s cluster)
- PostgreSQL: one instance, per-project databases
- Redis: one cluster, key prefix isolation per project/service
- See ADR-005 for full rationale

## Session guide
- Planning/architecture sessions: start here (cd $PROJECT-setup)
- Feature sessions: start in the relevant service directory
- See docs/local-development.md to run everything locally
```

---

## Backend (`$PROJECT-backend/CLAUDE.md`)

```markdown
# $PROJECT Backend — Session Context

## Global context (read these before starting work — IN THIS ORDER)
1. **Product description + scope: ../PROJECT-setup/docs/product.md** (always first)
2. Architecture: ../PROJECT-setup/docs/architecture.md
3. Auth: ../PROJECT-setup/docs/decisions/ADR-001-authentication.md
4. Observability: ../PROJECT-setup/docs/decisions/ADR-004-observability.md
5. Shared infra: ../PROJECT-setup/docs/decisions/ADR-005-shared-infrastructure.md
6. API contracts: ../PROJECT-setup/docs/api-contracts.md

## Stack
NestJS, PostgreSQL (Prisma), Redis (ioredis), Keycloak (auth provider)
OpenTelemetry SDK for traces, metrics, logs

## Auth model
- Keycloak handles login, logout, registration, SSO, token issuance
- Backend validates Keycloak-issued JWTs — does NOT issue its own tokens
- User identity and roles come from Keycloak token claims
- Never implement password management or session handling in this service
- Keycloak realm config lives in: ../PROJECT-setup/infra/keycloak/

## Observability
- OTel SDK initialized in main.ts before anything else
- Auto-instrumentation covers: HTTP, Prisma, Redis, NestJS internals
- Custom spans for business-critical operations (tenant resolution, billing checks)
- Structured logs include traceId and spanId for Loki correlation
- See ADR-004 for collector endpoint and configuration

## Redis key convention
[project]:[service]:[purpose]:[identifier]
Example: vela:backend:cache:tenant:abc123
Example: vela:backend:ratelimit:ip:1.2.3.4

## Project structure
src/
  modules/
    auth/        ← Keycloak token validation, role extraction
    tenants/     ← tenant CRUD, plan management
    users/       ← user profile, scoped to tenant (identity from Keycloak)
    [add modules as implemented]
  common/
    guards/      ← AuthGuard (validates Keycloak JWT), TenantGuard, RolesGuard
    interceptors/ ← logging, tracing
    filters/     ← global exception filter
    config/      ← ConfigService, env validation
  telemetry/     ← OTel SDK init, custom instrumentation helpers

## Hard rules
- AuthGuard + TenantGuard applied to every route — no exceptions
- Never query DB without tenant_id filter
- New endpoints: define contract in api-contracts.md first
- Migrations: never edit existing, never drop columns, always reversible
- Tests: integration tests per module, unit tests for complex logic
- Never import Keycloak admin client in request path — use only in setup/admin scripts

## Task management

Full protocol: ../PROJECT-setup/docs/session-protocol.md
Task files: ../PROJECT-setup/tasks/backend/

### Quick reference
- Session start: read this CLAUDE.md, then the task file for the module
- During: update tasks inline, add discovered tasks, mark blockers ⛔
- End: append session summary to task file
- Significant discovery → also create docs/meetings/YYYY-MM-DD-backend-[topic].md

### Rules
- Never mark complete unless code is committed
- Never delete tasks — mark [x] or ⛔
- Cross-service dependency: note as → [service/module]
- Tasks depending on unsettled ADR: mark ⏸️ pending decision → ADR-X

## Known issues / migration state
[Fill in during migration — remove when resolved]
```

---

## Frontend (`$PROJECT-frontend/CLAUDE.md`)

```markdown
# $PROJECT Frontend — Session Context

## Global context (read these before starting work — IN THIS ORDER)
1. **Product description + scope: ../PROJECT-setup/docs/product.md** (always first)
2. Architecture: ../PROJECT-setup/docs/architecture.md
3. Auth: ../PROJECT-setup/docs/decisions/ADR-001-authentication.md
4. Observability: ../PROJECT-setup/docs/decisions/ADR-004-observability.md
5. API contracts: ../PROJECT-setup/docs/api-contracts.md

## Stack
Next.js 16 (app router), TypeScript, Tailwind CSS, shadcn/ui,
TanStack Query, Zustand, axios

## Auth model
- Keycloak handles login/logout via OIDC redirect flow
- Use Auth.js v5 or @keycloak/keycloak-js — do NOT implement auth UI manually
- Access token stored in httpOnly session cookie — never localStorage
- Token refresh handled by the auth library, not manually
- Protected routes: middleware checks session, redirects to Keycloak if missing

## Observability
- @vercel/otel or @opentelemetry/sdk-node for server components/route handlers
- Web Vitals reported as OTel metrics
- Errors forwarded to OTel collector — see ADR-004

## Project structure
app/
  (auth)/          ← Keycloak callback handler, session setup
  (dashboard)/     ← authenticated app shell + features
  api/             ← Next.js route handlers (thin proxies to backend)
components/
  ui/              ← shadcn components (do not edit directly)
  [feature]/       ← feature-specific components
lib/
  api/             ← typed API client, axios instance + interceptors
  store/           ← Zustand stores (UI state only, not auth)

## Hard rules
- All API calls via TanStack Query — never raw fetch in components
- Auth state comes from Keycloak session — do not duplicate in Zustand
- Never implement a login form — Keycloak login page handles this
- Check api-contracts.md before building any data-fetching feature
- Server components by default, client components only when interactive
- Never store sensitive data in localStorage or sessionStorage

## Task management

Full protocol: ../PROJECT-setup/docs/session-protocol.md
Task files: ../PROJECT-setup/tasks/frontend/

### Quick reference
- Session start: read this CLAUDE.md, then task file + api-contracts.md
- End: append session summary to task file
- Significant discovery → docs/meetings/YYYY-MM-DD-frontend-[topic].md

### Rules
- Never mark complete unless code is committed
- Tasks depending on unsettled ADR: mark ⏸️ pending decision → ADR-X

## Known issues / migration state
[Fill in during migration — remove when resolved]
```

---

## Mobile (`$PROJECT-mobile/CLAUDE.md`)

```markdown
# $PROJECT Mobile — Session Context

## Global context (read these before starting work — IN THIS ORDER)
1. **Product description + scope: ../PROJECT-setup/docs/product.md** (always first)
2. Architecture: ../PROJECT-setup/docs/architecture.md
3. Auth: ../PROJECT-setup/docs/decisions/ADR-001-authentication.md
4. API contracts: ../PROJECT-setup/docs/api-contracts.md

## Stack
React Native, TypeScript, React Navigation (stack + tab),
TanStack Query, Zustand, MMKV (storage), axios

## Auth model
- Keycloak OIDC via react-native-app-auth
- Tokens stored in MMKV (encrypted) — never AsyncStorage
- Access token attached to all API requests via axios interceptor
- Refresh handled by react-native-app-auth token refresh flow

## Hard rules
- Same API contracts as web — no mobile-specific endpoints without justification
- New endpoint needed: document in api-contracts.md first, discuss with backend
- Test on both iOS and Android before marking feature done
- Offline-first for read operations where feasible

## Task management

Full protocol: ../PROJECT-setup/docs/session-protocol.md
Task files: ../PROJECT-setup/tasks/mobile/

### Quick reference
- Session start: read this CLAUDE.md, then task file + api-contracts.md
- End: append session summary to task file
- Significant discovery → docs/meetings/YYYY-MM-DD-mobile-[topic].md

## Known issues / migration state
[Fill in during migration — remove when resolved]
```

---

## Website / Marketing (`$PROJECT-website/CLAUDE.md`)

```markdown
# $PROJECT Website — Session Context

## What this is
Public marketing site + subscription signup flow.
Separate Next.js deployment. No authenticated app features here.
Signup triggers Stripe checkout → webhook → backend creates tenant.

## Global context
1. **Product description + scope: ../PROJECT-setup/docs/product.md** (always first)
2. Architecture: ../PROJECT-setup/docs/architecture.md
3. API contracts: ../PROJECT-setup/docs/api-contracts.md

## Stack
Next.js 16, TypeScript, Tailwind CSS, Stripe

## Signup flow
User clicks CTA → Stripe Checkout (hosted) → checkout.session.completed webhook
→ POST /api/v1/tenants/activate (backend) → tenant + admin user created in Keycloak
→ redirect to app login (Keycloak login page)

## Hard rules
- No Keycloak integration here — website is fully public
- Stripe webhook: always verify signature before processing
- Performance first: server components, minimal client JS, good Core Web Vitals
- No user data stored on website — everything goes to backend

## Pages
/                  ← landing
/pricing           ← plan cards + Stripe Checkout trigger
/signup/success    ← post-checkout confirmation page

## Task management

Full protocol: ../PROJECT-setup/docs/session-protocol.md
Task files: ../PROJECT-setup/tasks/website/

### Quick reference
- Session start: read this CLAUDE.md, then task file + api-contracts.md
- End: append session summary to task file
- Significant discovery → docs/meetings/YYYY-MM-DD-website-[topic].md

## Known issues / migration state
[Fill in during migration — remove when resolved]
```
