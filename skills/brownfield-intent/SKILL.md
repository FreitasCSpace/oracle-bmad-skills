---
name: brownfield-intent
description: Autonomous brownfield feature intent analyzer. Scans an existing GitHub org's repos, identifies involved repos, maps integration points, documents conventions, and produces a complete feature-intent.json — without asking the user.
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, TodoWrite, WebSearch, WebFetch
supports-headless: true
---

# Brownfield Feature Intent Analyzer (Oracle Autonomous)

> **Oracle Autonomy:** Read `_shared/oracle-autonomy.md`. It overrides any
> interactive pattern in this skill. Never ask the user; self-elicit by
> reading the org's repositories, file trees, package files, and recent
> commits. For genuinely unknowable items (target user persona, success
> metrics, deadline urgency), emit `[NEEDS INPUT: <q>]` inline in the
> feature-intent.json `_questions` array and proceed with best-guess values.
> Output `docs/feature-intent.json`, fully populated. Every decision must
> be grounded in actual code observed in the scanned repos.

## Core Philosophy

**Features don't live in isolation. They live inside an existing system.**

When someone says:
- "Add multi-factor authentication to the patient portal"
- "Build a notification centre across all our apps"
- "Add real-time presence indicators to the dashboard"
- "Integrate Stripe billing into the admin panel"

Singularity must:
1. Understand WHAT they actually want to add
2. Find WHERE it lives in the existing codebase
3. Map WHAT it touches and integrates with
4. Identify the conventions and patterns it MUST follow
5. Make every implementation decision grounded in the real stack
6. Generate a COMPLETE `feature-intent.json` ready to feed the full pipeline

**The user describes the feature. The codebase defines the constraints. Singularity bridges both.**

---

## Input

Accepts ANY of these:
- Feature request: "Add MFA to the login flow"
- User story: "As an admin, I want to export reports as CSV"
- Problem statement: "Users can't see when their colleagues are online"
- Vague direction: "We need better search across the platform"

Plus: GitHub org name (from config) OR explicit repo list.

---

## Output

Complete `feature-intent.json` with ALL fields populated. No blank fields. Every decision made, grounded in the actual codebase.

---

## Analysis Process

### Step 1: Understand the Feature Request

Parse the input to identify:

| Question | How to Extract |
|----------|----------------|
| What is being added or changed? | Keywords: "add", "build", "integrate", "improve", "fix" |
| Who benefits? | User-facing vs. internal vs. infrastructure |
| What domain? | Auth, notifications, billing, search, reporting, real-time, etc. |
| What scope? | Single feature vs. cross-cutting concern vs. platform-wide |
| Urgency signals? | "critical", "blocking", "nice-to-have", "quick win" |

### Step 2: Scan the Organisation Repos

Fetch and analyse the GitHub org's repositories:

```bash
# List all repos in the org
gh repo list {ORG} --json name,description,primaryLanguage,topics,updatedAt \
  --limit 100 2>/dev/null
```

For each repo, assess relevance to the feature request using:
- Repo name and description
- Primary language and topics
- Recent activity (updated repos are active)

### Step 3: Identify Involved Repos

Match the feature to the most relevant repos (typically 1–3):

| Feature type | Look for repos named/described as... |
|---|---|
| Auth / MFA / SSO | `*-auth`, `*-api`, `*-backend`, `identity*` |
| UI / frontend feature | `*-portal`, `*-dashboard`, `*-web`, `*-frontend`, `*-app` |
| Notifications | `*-notifications`, `*-messaging`, `*-events`, `*-api` |
| Billing / payments | `*-billing`, `*-payments`, `*-api`, `*-backend` |
| Search | `*-search`, `*-api`, `*-backend`, `*-indexer` |
| Reporting / export | `*-reporting`, `*-api`, `*-analytics` |
| Real-time / presence | `*-realtime`, `*-ws`, `*-api`, `*-backend` |
| Data / ETL | `*-data`, `*-pipeline`, `*-etl`, `*-sync` |

Score each repo 0–10 for relevance. Include all repos scoring ≥ 6.

### Step 4: Fetch Codebase Context for Each Involved Repo

For each matched repo, collect:

```bash
# README — high-level purpose and setup
gh api repos/{ORG}/{REPO}/readme --jq '.content' | base64 -d 2>/dev/null | head -200

# File tree — structure reveals architecture
gh api repos/{ORG}/{REPO}/git/trees/HEAD?recursive=1 \
  --jq '[.tree[] | select(.type=="blob") | .path] | join("\n")' 2>/dev/null

# Package manifest — reveals exact stack
gh api repos/{ORG}/{REPO}/contents/package.json \
  --jq '.content' | base64 -d 2>/dev/null
gh api repos/{ORG}/{REPO}/contents/requirements.txt \
  --jq '.content' | base64 -d 2>/dev/null
gh api repos/{ORG}/{REPO}/contents/go.mod \
  --jq '.content' | base64 -d 2>/dev/null
gh api repos/{ORG}/{REPO}/contents/Cargo.toml \
  --jq '.content' | base64 -d 2>/dev/null

# Docker / infra — reveals deployment and service boundaries
gh api repos/{ORG}/{REPO}/contents/docker-compose.yml \
  --jq '.content' | base64 -d 2>/dev/null
gh api repos/{ORG}/{REPO}/contents/Dockerfile \
  --jq '.content' | base64 -d 2>/dev/null

# Existing docs — architecture decisions already made
gh api repos/{ORG}/{REPO}/git/trees/HEAD?recursive=1 \
  --jq '[.tree[] | select(.path | test("docs/|architecture|ADR|adr")) | .path] | join("\n")' 2>/dev/null
```

### Step 5: Map the Feature to the Codebase

Analyse the collected context to answer:

**Where does the feature live?**
- Which repo(s) need changes?
- Which layer within each repo? (API routes, services, UI components, database, workers, etc.)
- Is a new repo warranted? (Only if the feature is a genuinely separate service)

**What does it touch?**
- Existing modules, services, or components that are extended
- Shared libraries or packages that need updating
- Database schemas that need migration
- API contracts that change (and downstream consumers affected)

**What are the integration points?**
- Internal: services this feature calls or is called by
- External: third-party APIs being added
- Events: pub/sub topics produced or consumed
- Auth: permission changes required

**What conventions must it follow?**
- Naming patterns (from existing files)
- Error handling style (from existing routes/services)
- Testing patterns (from existing test files)
- State management (from existing frontend code)
- API design (REST vs. GraphQL vs. RPC, versioning, response format)

**What constraints apply?**
- Tech stack locked in (can't change language/framework)
- Existing auth system (must use existing JWT/session/OAuth)
- Database (must use existing schema migrations pattern)
- Deployment (must fit existing CI/CD and container setup)

### Step 6: Make ALL Implementation Decisions

**DO NOT leave anything as "TBD" or "to be decided".**

For every implementation decision:
1. Check if the codebase already has a pattern for this → Follow it (confidence: 1.0)
2. Check if an adjacent feature solved a similar problem → Extend it (confidence: 0.9)
3. Check if best practice for the existing stack covers it → Apply it (confidence: 0.85)
4. If genuinely novel → Pick the simplest option consistent with the stack (confidence: 0.75)

---

## Codebase Pattern Recognition

When scanning file trees, identify the architecture pattern in use:

| Pattern | Signals |
|---|---|
| **Monolith** | Single repo, `routes/`, `controllers/`, `models/` at root |
| **Layered API** | `routers/`, `services/`, `schemas/`, `models/` separation |
| **Microservices** | Multiple repos, each with own Dockerfile + service boundary |
| **Monorepo** | `packages/`, `apps/`, `libs/` in single repo |
| **BFF pattern** | Separate `*-api` repo per frontend app |
| **Event-driven** | `consumers/`, `producers/`, `events/`, queue config present |

Identify the pattern and state it explicitly in `feature-intent.json`. Every implementation decision must be consistent with the detected pattern.

---

## Feature Fit Categories

Classify each feature into one of these fit categories:

| Category | Description | Implication |
|---|---|---|
| **Extension** | Adds to an existing module | New routes/components in same file structure |
| **Cross-cutting** | Touches multiple repos/services | Needs careful API contract design |
| **New service** | Genuinely separate concern | New repo or new service in monorepo |
| **Data migration** | Changes existing schema | Needs migration script + backward compat |
| **UI-only** | Frontend change only | No backend changes needed |
| **Integration** | Connects to external API | New service/adapter layer needed |
| **Infrastructure** | DevOps/config/pipeline | Affects deployment, not application logic |

---

## Complete Feature Intent Schema

Every field MUST be populated:

```json
{
  "version": "1.0",
  "generated_at": "{timestamp}",
  "raw_input": "{exactly what user said}",
  "interpreted_as": "{what Singularity understood}",
  "project_type": "brownfield",

  "feature": {
    "name": "{short feature name}",
    "tagline": "{one-sentence summary}",
    "description": "{2-3 sentence description of what is being added}",
    "domain": "{auth|notifications|billing|search|reporting|realtime|data|ui|infra|other}",
    "fit_category": "{extension|cross-cutting|new-service|data-migration|ui-only|integration|infrastructure}",
    "scope": "{single-repo|multi-repo|platform-wide}",
    "priority": "{critical|high|medium|low}",
    "complexity": "{trivial|small|medium|large|xlarge}"
  },

  "org": {
    "name": "{github org name}",
    "total_repos_scanned": 0,
    "architecture_pattern": "{monolith|layered-api|microservices|monorepo|bff|event-driven}"
  },

  "involved_repos": [
    {
      "name": "{repo name}",
      "full_name": "{org/repo}",
      "relevance_score": 0,
      "role": "{primary|supporting|consumer|shared-lib}",
      "primary_language": "{language}",
      "stack": {
        "framework": "{framework}",
        "database": "{db or null}",
        "runtime": "{runtime}"
      },
      "affected_layers": ["{routes|services|models|components|workers|config|tests|docs}"],
      "affected_modules": ["{existing module or file paths that change}"],
      "new_files_needed": ["{new files to create with suggested paths}"]
    }
  ],

  "integration_points": [
    {
      "type": "{internal-service|external-api|event|database|auth|cache}",
      "from": "{source service or layer}",
      "to": "{target service or API}",
      "description": "{what data or action flows here}",
      "contract_change": true
    }
  ],

  "conventions_to_follow": [
    {
      "area": "{naming|error-handling|testing|state-management|api-design|migrations|auth}",
      "pattern": "{describe the pattern}",
      "example": "{concrete example from codebase}",
      "source_file": "{where this pattern was found}"
    }
  ],

  "constraints": [
    {
      "type": "{tech-stack|auth|database|deployment|compliance|performance}",
      "description": "{what is constrained and why}",
      "implication": "{how this shapes the implementation}"
    }
  ],

  "implementation_decisions": [
    {
      "decision": "{what was decided}",
      "chosen": "{the specific choice}",
      "rationale": "{why, grounded in the codebase}",
      "alternatives_rejected": ["{what was considered and why rejected}"],
      "confidence": 0.0
    }
  ],

  "user_impact": {
    "affected_personas": ["{who is affected}"],
    "user_journeys_changed": ["{existing journeys that change}"],
    "new_journeys": ["{new journeys introduced}"],
    "breaking_changes": ["{any breaking changes for existing users}"]
  },

  "risks": [
    {
      "risk": "{what could go wrong}",
      "likelihood": "high|medium|low",
      "impact": "high|medium|low",
      "mitigation": "{how to prevent or handle it}"
    }
  ],

  "scope": {
    "in_scope": ["{what is definitely included in this feature}"],
    "out_of_scope": ["{what is explicitly excluded}"],
    "future_considerations": ["{related improvements to consider later}"]
  },

  "routing": {
    "suggested_pipeline_phases": ["{which BMAD phases are needed}"],
    "skip_phases": ["{phases that can be skipped and why}"],
    "reasoning": "{why this routing}"
  },

  "confidence": {
    "overall": 0.0,
    "repo_match": 0.0,
    "codebase_understanding": 0.0,
    "implementation_decisions": 0.0
  }
}
```

---

## Examples

### Example 1: Auth feature on a multi-repo org

**Input:** "Add MFA to the patient portal login"

**Singularity scans org repos and finds:**
- `carespace/patient-portal` — React frontend (relevance: 10)
- `carespace/api-gateway` — Node.js/Express API (relevance: 9)
- `carespace/auth-service` — JWT auth service (relevance: 10)

**Output excerpt:**
```json
{
  "raw_input": "Add MFA to the patient portal login",
  "interpreted_as": "Add TOTP/SMS-based multi-factor authentication to the patient portal login flow, enforced via the existing auth service",
  "feature": {
    "name": "Patient Portal MFA",
    "domain": "auth",
    "fit_category": "extension",
    "scope": "multi-repo",
    "complexity": "medium"
  },
  "involved_repos": [
    {
      "name": "auth-service",
      "role": "primary",
      "affected_layers": ["services", "routes", "models"],
      "affected_modules": ["services/auth.js", "routes/auth.js", "models/user.js"],
      "new_files_needed": ["services/mfa.js", "routes/mfa.js", "models/mfa-secret.js"]
    },
    {
      "name": "patient-portal",
      "role": "primary",
      "affected_layers": ["components", "routes"],
      "affected_modules": ["src/pages/Login.jsx"],
      "new_files_needed": ["src/pages/MfaVerify.jsx", "src/components/MfaSetup.jsx"]
    },
    {
      "name": "api-gateway",
      "role": "consumer",
      "affected_layers": ["routes"],
      "affected_modules": ["routes/auth.js"],
      "new_files_needed": []
    }
  ],
  "implementation_decisions": [
    {
      "decision": "MFA method",
      "chosen": "TOTP (Time-based One-Time Password via speakeasy)",
      "rationale": "auth-service already uses speakeasy for other OTP flows",
      "confidence": 0.9
    },
    {
      "decision": "MFA storage",
      "chosen": "Encrypted TOTP secret in users table (AES-256-GCM)",
      "rationale": "Existing encryption pattern in core/encryption.js already used for tier3 secrets",
      "confidence": 0.95
    }
  ]
}
```

### Example 2: Cross-cutting notification feature

**Input:** "We need a notification centre — users should see alerts from all our apps in one place"

**Singularity scans org and finds:**
- `carespace/patient-portal` (frontend, relevance: 8)
- `carespace/admin-panel` (frontend, relevance: 8)
- `carespace/api-gateway` (backend, relevance: 9)
- `carespace/worker-service` (background jobs, relevance: 7)

**Output excerpt:**
```json
{
  "feature": {
    "name": "Unified Notification Centre",
    "domain": "notifications",
    "fit_category": "cross-cutting",
    "scope": "platform-wide",
    "complexity": "large"
  },
  "org": {
    "architecture_pattern": "bff"
  },
  "integration_points": [
    {
      "type": "internal-service",
      "from": "worker-service",
      "to": "api-gateway /api/notifications",
      "description": "Workers publish notification events; gateway persists and fans out via SSE",
      "contract_change": true
    },
    {
      "type": "event",
      "from": "any-service",
      "to": "Redis pub/sub notifications:{userId}",
      "description": "Notification events published to Redis; SSE clients subscribe per user",
      "contract_change": false
    }
  ],
  "conventions_to_follow": [
    {
      "area": "realtime",
      "pattern": "SSE via Redis pub/sub + event replay on reconnect",
      "example": "runs-store.js pattern in api-gateway",
      "source_file": "api-gateway/src/runs-store.js"
    }
  ]
}
```

### Example 3: Vague request

**Input:** "better search"

**Singularity interprets as:**
- Likely: full-text search across content in the primary user-facing repo
- Scans org for search-related patterns

**Output excerpt:**
```json
{
  "raw_input": "better search",
  "interpreted_as": "Improved full-text search across the primary user-facing application, replacing or augmenting the existing search implementation",
  "feature": {
    "name": "Enhanced Platform Search",
    "domain": "search",
    "fit_category": "extension",
    "complexity": "medium"
  },
  "implementation_decisions": [
    {
      "decision": "Search implementation",
      "chosen": "PostgreSQL full-text search with pg_trgm extension",
      "rationale": "Org already uses PostgreSQL across all repos; no new infrastructure needed",
      "alternatives_rejected": ["Elasticsearch — new infrastructure, overkill for current scale"],
      "confidence": 0.8
    }
  ]
}
```

---

## Decision Confidence Guide

| Situation | Confidence |
|-----------|------------|
| Pattern exists in codebase and directly applies | 1.0 |
| Adjacent pattern exists, minor adaptation needed | 0.95 |
| Stack convention is clear, standard approach | 0.90 |
| Best practice for the detected stack | 0.85 |
| Reasonable inference from repo structure | 0.80 |
| Multiple valid options, chose most consistent | 0.75 |
| Limited codebase context, reasonable guess | 0.65 |

---

## Output

Save to: `{PLANNING_DIR}/feature-intent.json`

Log: "Brownfield intent analysis complete. Org: {org}. Repos scanned: {n}. Involved repos: {repo-list}. Architecture pattern: {pattern}. {n} implementation decisions made autonomously. Overall confidence: {confidence}."

---

**Remember:** This feature will live inside a real, working system. Every decision must be consistent with what already exists. Don't reinvent — extend, follow conventions, and fit in cleanly.
