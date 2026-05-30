---
name: create-project
description: >
  Scaffolds a complete hybrid monorepo project structure with Claude Code sessions,
  Obsidian vault integration, markdown-based task tracking (agent/session-writable),
  and ArgoCD deployment. Use whenever a user wants to start a new project, says
  "create project structure", "scaffold new project", "set up project layout",
  "init project", or wants to migrate an existing messy project into a clean structure.
  Also triggers when user asks about setting up Claude Code with Obsidian, or wants
  a multi-service SaaS project skeleton. Works for new projects and migration of existing ones.
  Stack defaults: NestJS + Next.js, Keycloak auth, k3s HA cluster (3 masters 2 workers),
  Bitbucket Pipelines CI/CD with self-hosted runner, OpenTelemetry + Grafana/Prometheus/
  Loki/Tempo observability, shared Redis and PostgreSQL on cluster.
---

# create-project skill

Scaffolds a complete hybrid monorepo: setup/docs repo + independent service repos,
Obsidian vault wired to docs, CLAUDE.md chain, markdown task system (readable and
writable by Claude Code sessions and agents), ADR scaffolds (discussion-first, never
pre-filled), and ArgoCD manifests.

Key principle: ADR files are scaffolds for discussion — never pre-filled with assumed
decisions. After scaffold is created, walk through each ADR's questions before any
implementation session starts.

---

## Phase 0 — Interview

Before touching the filesystem, collect two groups of answers.

### Group A — Technical (required)
1. **Project name** (slug, lowercase, e.g. `vela`)
2. **Services** — which apply: backend / frontend / mobile / website / other
3. **Tech stack per service** — ask only if not obvious from context
4. **Existing project?** — if yes, get the path; run migration flow (see Phase 5)
5. **Infra** — k3s HA (default) / docker-compose only / other

### Group B — Product scope (required — drives product.md)
6. **One-sentence product description** — what does it do?
7. **Primary user** — who uses it, and what do they do today without it?
8. **Problem being solved** — the pain point in users' own words
9. **Out of scope (at least 2-3)** — what this product will NOT do; the explicit scope anchor
10. **Current stage** — pre-launch / launched / scaling / pivot
11. **Success criteria** — how you'll know it works (measurable if possible)

### Group C — Remote repos (optional)
12. **Create remote repos automatically?** — yes / no / skip — if yes, get host + workspace/org
    (full flow in Phase 1.5, requires confirmation before any remote action)

### Group D — Open decisions
13. **Which ADRs need immediate discussion?** — walk through ADR questions before sessions start

Do not proceed until you have answers to all of Group A and Group B.
Product scope answers are not optional — they prevent the most common failure mode
of agent-driven development: building technically excellent things that aren't what
the product needs.

### Version defaults (as of May 2026)
Pin to current LTS / Active maintenance versions. If user is migrating from older
versions, note in CLAUDE.md known-issues that upgrades may be needed.

- Node.js: **24.x LTS** (Krypton, supported until April 2028)
- Next.js: **16.x** (Active LTS since Oct 2025)
- NestJS: **11.x** (v12 with ESM expected Q3 2026)
- React: **19.x** (pinned by Next.js 16)
- Keycloak: **26.x** (latest 26.6.x; native OTel support from 26.5)
- Prisma: **6.x**
- Auth.js (formerly next-auth): **v5**
- OpenTelemetry JS SDK: **1.x**

The architecture.md template includes a version-pinning table — populate it with
the above and update it when upgrades happen.

---

## Sensitive operation confirmation rules

Some operations have consequences that extend beyond the local scaffold. Before
executing any of these, the skill MUST stop and explicitly ask the user to
confirm with a clear yes/no.

### Operations requiring confirmation
| Operation | Why | When |
|-----------|-----|------|
| Create remote git repos | Pushes to third-party service | Phase 1.5 |
| `git remote add origin <url>` | Modifies local git config | Phase 1.5 |
| `git push --set-upstream` | First push to remote, visible to others | Phase 1.5 |
| Overwriting existing files | Destructive, can lose work | Any phase if file exists |
| Reading from outside scaffold dir | Privacy, security | Phase 5 migration |

### Confirmation pattern
Always show what will happen before doing it. Example:

  About to create 4 Bitbucket repositories under workspace 'my-workspace':
    - my-workspace/vela-setup (private)
    - my-workspace/vela-backend (private)
    - my-workspace/vela-frontend (private)
    - my-workspace/vela-website (private)

  Continue? (yes/no)

If user says no: skip that operation, do NOT prompt again for the same operation,
continue with the rest of the skill. Print what was skipped at the end so the
user can do it manually.

### Things NOT requiring confirmation (safe defaults)
- `mkdir -p` of project subdirectories
- Writing template files into newly-created directories
- Creating symlinks within the project scaffold
- `git init` in a newly-created project directory (no destructive side effects)

If unsure whether an operation is sensitive, default to asking. Better to over-ask
than to silently surprise the user.

---

## Phase 1 — Directory scaffold

```bash
export PROJECT=<name>

mkdir -p $PROJECT && cd $PROJECT

# Setup repo
mkdir -p $PROJECT-setup/{docs/{decisions,api,meetings/.templates,claude-refs},tasks/{backend,frontend,mobile,website},infra/{docker,k8s/{backend,frontend,website},argocd/apps,keycloak,traefik,monitoring/{otel-collector,grafana,prometheus,loki,tempo}},scripts/{dev,deploy,db},.claude/{skills,agents}}

# Service repos (only for selected services)
mkdir -p $PROJECT-backend/.claude/{skills,agents}
mkdir -p $PROJECT-frontend/.claude/{skills,agents}
mkdir -p $PROJECT-mobile/.claude/{skills,agents}
mkdir -p $PROJECT-website/.claude/{skills,agents}

# Symlink tasks into docs so Obsidian vault sees both
ln -s ../tasks $PROJECT-setup/docs/tasks
```

---

## Phase 1.5 — Remote repo creation (optional, requires confirmation)

After local directories exist but before initializing them with git history,
optionally create remote repos and wire them up.

### Interview
Ask the user:
1. Create remote repos automatically? (yes/no/skip — if no/skip, jump to next phase)
2. Which git host? (bitbucket / github)
3. Workspace/org slug (Bitbucket workspace name, or GitHub org/user)
4. Visibility (private — default; warn before public)
5. For Bitbucket: which Project key to group under? (e.g. "PROJ")

### Credential check (silent, no action yet)
Before showing the confirmation prompt, check that credentials exist:

**Bitbucket:**
- Env vars: BITBUCKET_USER, BITBUCKET_APP_PASSWORD, BITBUCKET_WORKSPACE
- If any missing, print setup instructions and SKIP Phase 1.5

**GitHub:**
- Run: `gh auth status`
- If not authenticated, print setup instructions and SKIP Phase 1.5

Setup instructions to print when credentials missing:

  Bitbucket:
    1. Generate an App Password at:
       https://bitbucket.org/account/settings/app-passwords/
       Permissions needed: Repositories Write, Projects Read
    2. Export credentials in your shell:
       export BITBUCKET_USER="your-username"
       export BITBUCKET_APP_PASSWORD="the-generated-password"
       export BITBUCKET_WORKSPACE="your-workspace-slug"
    3. Re-run the skill or run Phase 1.5 manually later

  GitHub:
    1. Install gh CLI: brew install gh
    2. Authenticate: gh auth login
    3. Re-run the skill or run Phase 1.5 manually later

### Confirmation prompt
Show exactly what will be created, then ask:

  About to create [N] private repositories on [Bitbucket|GitHub] under
  [workspace/org name]:
    - [list each repo with full path]
  
  Then for each repo, will:
    - git init (in the local directory)
    - git remote add origin [url]
    - Create initial empty commit
    - git push --set-upstream origin main
  
  This will publish your initial structure to [Bitbucket|GitHub].
  Continue? (yes/no)

If user says no: skip Phase 1.5 entirely. Print instructions for manual setup
at the end. Do NOT ask again for this scaffold.

### Bitbucket execution (if confirmed)

For each repo:

```bash
# Create the repo via API
curl -X POST \
  -u "$BITBUCKET_USER:$BITBUCKET_APP_PASSWORD" \
  -H "Content-Type: application/json" \
  -d "{
    \"scm\": \"git\",
    \"is_private\": true,
    \"project\": { \"key\": \"$BITBUCKET_PROJECT_KEY\" }
  }" \
  "https://api.bitbucket.org/2.0/repositories/$BITBUCKET_WORKSPACE/$REPO_NAME"
```

If any repo creation fails (curl returns non-2xx):
- Stop the loop immediately
- Print which repos were created vs which failed
- Do NOT attempt to roll back created repos (user can delete via UI if desired)
- Print manual instructions for the failed ones

### GitHub execution (if confirmed)

```bash
for repo in $REPO_LIST; do
  gh repo create "$GH_ORG/$repo" --private --confirm
done
```

Same error handling — stop on failure, report what happened.

### Local git init + first push (for each successfully created remote)

```bash
cd $REPO_DIR
git init -b main
git add .
git commit -m "Initial scaffold: created by blueprint-kit/create-project"
git remote add origin "$REMOTE_URL"
git push --set-upstream origin main
```

If the local push fails (auth, network), stop and report. Do not retry silently.

### Skip flow output
If skipped (no/credentials missing), print at end of skill:

  Remote repos were not created. To do this manually:
  
  Bitbucket:
    For each of these repos, create at:
    https://bitbucket.org/[workspace]/workspace/projects/[PROJECT_KEY]
    Then locally for each repo:
      cd [repo-dir]
      git init -b main
      git add . && git commit -m "Initial scaffold"
      git remote add origin git@bitbucket.org:[workspace]/[repo].git
      git push --set-upstream origin main
  
  GitHub:
    Same pattern with gh CLI or the web UI.

---

## Phase 2 — CLAUDE.md chain

Write using `references/claude-md-templates.md`. Order: root first, then subprojects.

1. `$PROJECT-setup/CLAUDE.md` — global brain: stack, Keycloak, OTel, Redis conventions
2. `$PROJECT-backend/CLAUDE.md` — Keycloak JWT validation, OTel init, Prisma, task protocol
3. `$PROJECT-frontend/CLAUDE.md` — Keycloak OIDC via Auth.js v5, OTel, task protocol
4. `$PROJECT-mobile/CLAUDE.md` — react-native-app-auth, MMKV, task protocol (if applicable)
5. `$PROJECT-website/CLAUDE.md` — Stripe, no auth UI, task protocol (if applicable)

Rules:
- Decisions never duplicated — only referenced via relative path
- Every subproject CLAUDE.md includes the full task management protocol block
- Auth section in each template explicitly states: Keycloak handles auth, never roll your own

---

## Phase 3 — Core docs skeleton

Write minimal but real content — not empty placeholders:

```
$PROJECT-setup/docs/
  index.md                ← vault home, links all docs + task dashboard
  product.md              ← what this product is, for whom, explicit scope/out-of-scope
  architecture.md         ← services, auth model, tenancy, infra overview
  api-contracts.md        ← conventions, versioning policy (no auto-versioning), endpoints
  deployment.md           ← k3s cluster, ArgoCD, Bitbucket CI/CD flow, rollback
  local-development.md    ← docker-compose, Keycloak local setup, OTel local, scripts
  session-protocol.md     ← single source of session start/during/end protocol
  review-cycle.md         ← log of periodic ADR/architecture reconciliations
  strategic-review.md     ← log of quarterly product scope reviews
  decisions/
    ADR-001-authentication.md       ← Keycloak realm strategy, SSO, token lifetimes
    ADR-002-service-boundaries.md   ← what lives where
    ADR-003-deployment.md           ← k3s HA, Bitbucket runner, ArgoCD, image registry
    ADR-004-observability.md        ← OTel, Grafana/Prometheus/Loki/Tempo, alerting
    ADR-005-shared-infrastructure.md ← Redis key prefix model, PostgreSQL per-project DB
  meetings/               ← session reports, architecture discussions, external meetings
```

Use templates from `references/doc-templates.md`.

**After writing docs, walk through each ADR's "Questions to settle" section with the
user before any implementation session begins. Do not leave ADRs as DRAFT when
implementation is about to start.**

---

## Phase 4 — Task management system

Tasks live in markdown. Sessions and agents read/write them directly.
Obsidian + Dataview renders the PM dashboard across all modules.

### 4a — Task directory

```
$PROJECT-setup/tasks/
  README.md              ← Dataview PM dashboard
  backlog.md             ← unprioritized items
  /backend/
    _index.md            ← backend rollup + blocked items view
    foundation.md        ← session 1: scaffold, Keycloak guard, OTel, Prisma
    auth.md              ← session 2: auth module, token validation, tenant guard
    [module].md          ← created per session as work progresses
  /frontend/
    _index.md
    foundation.md        ← session 1: Next.js, Auth.js v5 + Keycloak, API client
    [feature].md
  /website/
    _index.md
    foundation.md        ← session 1: Next.js, Stripe checkout, webhook
  /mobile/               ← if applicable
    _index.md
    foundation.md
```

### 4b — Write task files

Use `references/task-templates.md`.

Files to create now:
- `tasks/README.md` — Dataview dashboard (5 views)
- `tasks/backlog.md` — empty, ready
- `tasks/[service]/_index.md` + `foundation.md` per selected service

Pre-populate foundation.md files with real tasks for declared stack.
NestJS backend foundation includes: OTel init, Keycloak JWT guard, Prisma setup,
ConfigService, global filters/pipes, docker-compose, health endpoints.
Next.js frontend foundation includes: Auth.js v5 + Keycloak OIDC, axios instance,
auth middleware, basic OTel.

### 4c — Task protocol block

Add to every subproject CLAUDE.md (already in templates):

```markdown
## Task management

See: ../PROJECT-setup/docs/session-protocol.md for full protocol.
Task files: ../PROJECT-setup/tasks/[service]/
```

The full protocol (session start, during, end, session report criteria) lives in
ONE place — `docs/session-protocol.md` — and is referenced from every subproject
CLAUDE.md. This prevents drift when the protocol evolves.

---

## Phase 4.5 — Feedback loop + Meetings

Use `references/meetings-and-feedback.md` to create:

- `docs/session-protocol.md` — single source of truth for session protocol
- `docs/review-cycle.md` — empty log, ready for first review entry
- `docs/meetings/README.md` — explains the three entry types (session-report,
  architecture-discussion, external-meeting)
- `docs/meetings/.templates/` — three templates ready to copy for new entries

Update `tasks/README.md` dashboard to include:
- "Recent Meetings & Reports" Dataview view
- "Open Action Items from Meetings" Dataview view

Update `project-setup/CLAUDE.md` to include the planning session protocol
(start-of-session checks + review-cycle procedure).

---

## Phase 5 — Migration flow (existing project)

Run before Phases 2-4 if migrating:

```bash
find /path/to/old-project -type f -name "*.md" | head -50
find /path/to/old-project -maxdepth 3 -type d
cat /path/to/old-project/package.json
```

Steps:
1. Infer stack from files — don't ask what's readable
2. Extract implicit decisions — auth, DB, patterns
3. Write ADRs retroactively — document what exists, including what's broken
4. Create honest CLAUDE.md — what exists, not what should exist
5. Create migration task files with known issues explicitly listed
6. Move, don't rewrite — structure first, cleanup in subsequent sessions

Migration task files should include a `## Known Issues` section:
```markdown
## Known Issues (migration state)
- [ ] #task [broken thing] — [description] ⛔ [what it blocks]
```

---

## Phase 6 — Obsidian + MCP setup

### 6a — Symlinks

```bash
# Subproject CLAUDE.md visible in vault
cd $PROJECT-setup/docs/claude-refs
ln -s ../../../$PROJECT-backend/CLAUDE.md backend.md
ln -s ../../../$PROJECT-frontend/CLAUDE.md frontend.md
ln -s ../../../$PROJECT-website/CLAUDE.md website.md   # if applicable
ln -s ../../../$PROJECT-mobile/CLAUDE.md mobile.md     # if applicable

# tasks/ already symlinked in Phase 1
```

### 6b — Obsidian setup checklist (print for user)

```
OBSIDIAN SETUP CHECKLIST
─────────────────────────────────────────
□ Open Obsidian
□ Create new vault → point to: /absolute/path/to/$PROJECT-setup/docs
□ Settings → Files & Links → Excluded files → add:
    claude-refs/     ← prevents symlink recursion
□ Community Plugins → enable → install:
    Dataview         ← required for task dashboard
    Templater        ← structured note creation
    Local REST API   ← required for Claude MCP bridge
□ Local REST API → enable → copy API key → save it
□ Open tasks/README.md → confirm Dataview dashboard renders
□ Open docs/index.md → confirm links to architecture, ADRs, tasks work
□ Check graph: architecture ↔ decisions ↔ api-contracts connected
─────────────────────────────────────────
NOTE: tasks/ is symlinked inside docs/ — Obsidian sees it as docs/tasks/
```

### 6c — MCP config

**IMPORTANT — correct file/location.** Claude Code reads project-scoped MCP servers
ONLY from a `.mcp.json` file at the directory where `claude` is launched. It does NOT
read `mcpServers` from `.claude/settings.json`, and there is no `mcp-config.json` that
Claude Code reads. Because planning sessions run from `$PROJECT-setup`, the file goes at
the SETUP REPO ROOT.

Write `$PROJECT-setup/.mcp.json`:

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "uvx",
      "args": ["mcp-obsidian"],
      "env": {
        "OBSIDIAN_API_KEY": "PASTE_YOUR_KEY_HERE",
        "VAULT_PATH": "/absolute/path/to/$PROJECT-setup/docs"
      }
    }
  }
}
```

Also write `$PROJECT-setup/.claude/settings.json` to auto-approve the project server
(otherwise Claude Code prompts for approval on first launch):

```json
{
  "enableAllProjectMcpServers": true
}
```

For Claude Desktop (macOS):
`~/Library/Application Support/Claude/claude_desktop_config.json`
— add the same `mcpServers` block and restart Claude Desktop.

Tell user:
- Replace `PASTE_YOUR_KEY_HERE` after installing the Local REST API plugin
- The server is loaded when `claude` is launched FROM `$PROJECT-setup` (the planning
  dir) — not from the parent monorepo dir. `cd $PROJECT-setup && claude`.
- Changes to `.mcp.json` require a session RESTART to take effect (no hot-reload)
- API key regenerates per machine — update `.mcp.json` on each new machine
- Install uv first: `brew install uv` (macOS)

---

## Phase 7 — ArgoCD + infra skeleton

Only if k3s confirmed.

```yaml
# $PROJECT-setup/infra/argocd/apps/$PROJECT-backend-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: $PROJECT-backend
  namespace: argocd
spec:
  project: $PROJECT
  source:
    repoURL: https://YOUR_GIT_HOST/YOUR_ORG/$PROJECT-setup
    targetRevision: main
    path: infra/k8s/backend
  destination:
    server: https://kubernetes.default.svc
    namespace: $PROJECT-backend
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

Repeat per service. Also write `infra/argocd/argocd-project.yaml`.

Create placeholder directories:
```
infra/k8s/backend/          ← deployment.yaml, service.yaml, configmap.yaml
infra/k8s/frontend/
infra/k8s/website/
infra/keycloak/             ← realm export, k8s manifests
infra/monitoring/
  otel-collector/           ← collector config (routes to Tempo/Prometheus/Loki)
  grafana/                  ← datasource configs, dashboard JSONs
  prometheus/               ← scrape configs
  loki/                     ← storage config
  tempo/                    ← storage config
```

Note in deployment.md: CI/CD runs on Bitbucket Pipelines with self-hosted runner.
Bitbucket builds image → pushes to registry → updates image tag in
$PROJECT-setup/infra/k8s/[service]/deployment.yaml → ArgoCD syncs.

---

## Phase 8 — Session strategy output

Print after scaffold is complete:

```
SESSION GUIDE FOR $PROJECT
─────────────────────────────────────────
BEFORE ANY IMPLEMENTATION SESSION:
  → Walk through all DRAFT ADRs in docs/decisions/
  → Settle: Keycloak realm strategy, Redis sharing, image registry, ArgoCD status
  → Update ADR status from DRAFT → Accepted before sessions start

PLANNING SESSIONS (use Opus):
  cd $PROJECT-setup && claude --model opus
  → Review tasks/README.md dashboard
  → Write/update ADRs, api-contracts, task files for next batch
  → Never implement here — this session orchestrates only

═══════════════════════════════════════════════════════════════
TWO WAYS TO RUN IMPLEMENTATION SESSIONS — choose per situation
═══════════════════════════════════════════════════════════════

OPTION A — ORCHESTRATED (recommended for batched implementation):
  Stay in the planning session. Spawn subagents via Task tool:

  In planning session, say:
    "Spawn a sonnet subagent in $PROJECT-backend to implement
     tasks/backend/auth.md per CLAUDE.md. In parallel, spawn
     another in $PROJECT-frontend for tasks/frontend/auth-ui.md."

  Master orchestrates, subagents implement, you stay in one terminal.
  Best for: well-specified parallel work, batch implementation, cost efficiency.

OPTION B — MANUAL TERMINALS (for exploratory or stateful work):
  Open separate terminals per service:
    cd $PROJECT-backend && claude --model sonnet
    cd $PROJECT-frontend && claude --model sonnet

  Each session reads its CLAUDE.md + task file independently.
  Best for: interactive debugging, exploratory work, single deep dive per module.

═══════════════════════════════════════════════════════════════

ORCHESTRATION LOOP (Option A pattern):
  1. Planning session (Opus): review dashboard, decide next batch
  2. Ensure task files exist for each module
  3. Spawn parallel subagents via Task tool (Sonnet by default)
  4. While subagents work: review ADRs, plan further ahead
  5. Subagents return summaries — read them, update planning
  6. Loop

MANUAL TERMINAL LOOP (Option B pattern, your current workflow):
  1. Planning session (Opus): plan next batch → close
  2. Service sessions (Sonnet): implement → report back via task summaries → close
  3. Planning session (Opus): review summaries → plan next batch → close
  4. Loop

MODEL DEFAULTS:
  - Planning / architecture / reviews: Opus 4.7
  - Implementation / debugging / tests: Sonnet 4.6
  - Trivial work (file moves, formatting): Haiku 4.5
─────────────────────────────────────────
```

---

## Output checklist

Before finishing:

- [ ] Directory structure created (including tasks/, infra/monitoring/ subdirs, infra/keycloak/, docs/meetings/.templates/)
- [ ] Phase 1.5 attempted: remote repos created OR skip path documented for user
- [ ] If remote repos created: git init + first push completed per repo with user confirmation
- [ ] CLAUDE.md files written — all reference docs/session-protocol.md AND docs/product.md (product first)
- [ ] docs/product.md created and FILLED IN with answers from Phase 0 Group B (not a blank template)
- [ ] docs/session-protocol.md created — single source of truth for session protocol
- [ ] docs/review-cycle.md created — empty log ready for first entry
- [ ] docs/strategic-review.md created — empty log for quarterly product scope reviews
- [ ] docs/meetings/README.md created — explains four entry types (added: strategic-review)
- [ ] docs/meetings/.templates/ — four templates (session-report, architecture-discussion, external-meeting, scope-concern)
- [ ] Core docs written with real content (not placeholders)
- [ ] All 5 ADRs created as DRAFT scaffolds with questions to settle
- [ ] Task files: README.md + backlog.md + _index.md + foundation.md per service
- [ ] tasks/README.md dashboard includes meetings/action-items/scope-creep Dataview views
- [ ] Task files use frontmatter `serves:` and `out-of-scope:` per module
- [ ] foundation.md files pre-populated with real stack-specific tasks
- [ ] Tasks that depend on undecided ADRs marked: ⏸️ pending decision → ADR-X
- [ ] tasks/ symlinked into docs/ for Obsidian
- [ ] Obsidian claude-refs/ symlinks created
- [ ] MCP config written to `$PROJECT-setup/.mcp.json` (NOT mcp-config.json / NOT settings.json mcpServers) + `.claude/settings.json` with enableAllProjectMcpServers; user told to launch from $PROJECT-setup and restart
- [ ] Obsidian setup checklist printed
- [ ] ArgoCD manifests + infra placeholder dirs created (if k3s confirmed)
- [ ] Session guide printed
- [ ] User reminded: settle DRAFT ADRs before starting implementation sessions

---

## Reference files

- `references/claude-md-templates.md` — CLAUDE.md per service (Keycloak, OTel, task protocol reference)
- `references/doc-templates.md` — ADR scaffolds (discussion-first), architecture, api-contracts
- `references/task-templates.md` — Dataview dashboard, foundation task files per service
- `references/meetings-and-feedback.md` — three loops, meeting templates, review cycle
