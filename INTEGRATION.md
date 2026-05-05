# Oracle Integration Guide

How `carespace-bmad_workflow/backend/services/bmad.js` invokes these skills.

## TL;DR

Oracle has 5 UI phases. Each phase is one or two `claude -p` subprocess invocations. The skills in this repo provide the role expertise; Oracle's backend provides the autonomy preamble, prior-artifacts injection, EXECUTION SCOPE, and the gate machinery.

## Phase pipeline

```
intent ─► analysis ─► planning ─► solutioning ─► implementation
   │         │           │            │              │
   │         │           │            │              ├─► [stage 1] scrum-master ─► docs/stories/*.md
   │         │           │            │              │
   │         │           │            │              └─► [stage 2] developer × N (per-story loop)
   │         │           │            │                       │
   │         │           │            │                       ├─► PR per story
   │         │           │            │                       └─► ephemeral env per PR
   │         │           │            │
   │         │           │            └─► system-architect (+ ux-designer refines)
   │         │           │
   │         │           ├─► product-manager (parallel)
   │         │           └─► ux-designer     (parallel, skipped if API-only)
   │         │
   │         └─► business-analyst
   │
   └─► creative-intelligence
```

Between every Oracle phase: human gate (Approve / Edit inline / Request revision).

## Subprocess invocation

```bash
claude -p \
  --verbose \
  --output-format stream-json \
  --dangerously-skip-permissions \
  --model "$CLAUDE_MODEL" \
  < <prompt-on-stdin>
```

Subprocess `cwd` is the project workspace (a real git checkout for the implementation phase; a docs-only directory for upstream phases is also fine but a checkout works for all).

## Prompt structure (every invocation)

```
[1] SYSTEM PROMPT  ─ written to stdin first
    ┌─────────────────────────────────────────────────────────┐
    │ <skills/_shared/oracle-autonomy.md verbatim>            │
    │                                                         │
    │ Activate skill: <skill-name>                            │
    │ Skill location: <PROJECT_ROOT>/.claude/skills/<skill>/  │
    └─────────────────────────────────────────────────────────┘

[2] USER PROMPT    ─ appended after a blank line
    ┌─────────────────────────────────────────────────────────┐
    │ ## EXECUTION SCOPE                                      │
    │ - PROJECT_ROOT: /workspace/<id>                         │
    │ - PLANNING_DIR: docs                                    │
    │ - Project type: greenfield | brownfield                 │
    │ - Phase: <oracle-phase>                                 │
    │ - Output path(s): <list>                                │
    │ - Flags: [--skip-analysis] [--quick-dev "<intent>"]    │
    │                                                         │
    │ ## PRIOR APPROVED ARTIFACTS                             │
    │ <full content of upstream docs/*.md, in order>          │
    │                                                         │
    │ ## RULES                                                │
    │ - Execute the workflow fully and autonomously           │
    │ - Do NOT show phase gates ([A]/[E]/[S]/[R])             │
    │ - Do NOT proceed to the next phase                      │
    │ - Mark unknowns as [NEEDS INPUT: <q>]                   │
    │ - Print one-line [status] updates after each major step │
    └─────────────────────────────────────────────────────────┘
```

## Per-phase invocation details

### Phase: `intent`

```js
{
  skill: 'creative-intelligence',
  outputs: ['docs/intent.json'],
  parallel: false,
  flags: { skipAnalysis, quickDevIntent }
}
```

Sets `project.level` (0-4) based on intent complexity. Auto-skips downstream phases for low-level projects (Level 0-1 skip `ux-spec`).

### Phase: `analysis`

```js
{
  skill: 'business-analyst',
  outputs: ['docs/brief.md'],
  parallel: false,
  upstream: ['docs/intent.json']
}
```

### Phase: `planning`

**Two skills run in parallel:**

```js
[
  {
    skill: 'product-manager',
    outputs: ['docs/prd.md'],
    upstream: ['docs/intent.json', 'docs/brief.md']
  },
  {
    skill: 'ux-designer',
    outputs: ['docs/ux-spec.md'],
    upstream: ['docs/intent.json', 'docs/brief.md'],
    skip_if: project.type === 'api-only' || project.level <= 1
  }
]
```

Backend dispatches both subprocesses concurrently, streams both via SSE (multiplex by `skill_id`), waits for both. Phase enters `awaiting_review` only when both complete.

### Phase: `solutioning`

```js
{
  skill: 'system-architect',
  outputs: ['docs/architecture.md'],
  parallel: false,
  upstream: ['docs/intent.json', 'docs/brief.md', 'docs/prd.md', 'docs/ux-spec.md']
}
```

After approval, optionally invoke `ux-designer` in refinement mode against the architecture (e.g., to add tech-aware component specs). This is a sub-revision, not a separate Oracle phase.

### Phase: `implementation`

**This phase has its own internal state machine** — it is not a single Claude run.

#### Stage 1: Story breakdown

```js
{
  skill: 'scrum-master',
  outputs: ['docs/stories/<id>.md', ...],
  parallel: false,
  upstream: ['all of the above']
}
```

After this completes and is approved, Oracle creates one row per story in a new `story_runs` table (see "Schema additions" below).

#### Stage 2: Per-story dev loop

For each story whose `depends_on` deps are all `merged`:

```js
{
  skill: 'developer',
  invocation: 'per-story',
  cwd: '<workspace>/<project-id>',           // real git checkout
  branch: 'story/<id>-<slug>',                // pre-created by scheduler
  env: {
    STORY_FILE: 'docs/stories/<id>.md',
    STORY_ID: '<id>',
    BASE_BRANCH: 'develop',
    TEST_CMD: '<from story frontmatter>',
    BUILD_CMD: '<from story frontmatter>',
    LINT_CMD: '<from story frontmatter>',
    MAX_RETRIES: 3,
    GH_TOKEN: '<decrypted from settings>'
  },
  expected_sentinel: /\[STORY-(DONE|BLOCKED)\]/
}
```

Oracle streams the developer skill's stdout, parses the trailing sentinel, updates `story_runs.status` accordingly, and triggers ephemeral-env deploy on `STORY-DONE`.

Concurrency: configurable per-project, default 2 parallel stories. Don't go higher without verifying disk/test-runner capacity in the workspace.

## Schema additions (Oracle backend)

```sql
-- New: track per-story implementation runs
CREATE TABLE story_runs (
  id              TEXT PRIMARY KEY,
  project_id      TEXT REFERENCES projects(id),
  story_id        TEXT NOT NULL,                 -- matches story_id in story file frontmatter
  story_file      TEXT NOT NULL,                 -- e.g., docs/stories/ABC-12.md
  branch          TEXT NOT NULL,                 -- story/ABC-12-user-password-reset
  status          TEXT NOT NULL,                 -- pending|running|pr_open|merged|blocked|cancelled
  attempts        INTEGER DEFAULT 0,
  pr_url          TEXT,
  pr_number       INTEGER,
  preview_url     TEXT,                          -- ephemeral env URL
  last_sentinel   TEXT,                          -- raw [STORY-DONE]/[STORY-BLOCKED] line
  last_error      TEXT,
  depends_on      JSONB,                         -- ["ABC-3","ABC-7"]
  created_at      TIMESTAMPTZ DEFAULT now(),
  updated_at      TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX ON story_runs(project_id, status);

-- Existing: phases table stays. The 'implementation' row in phases is a
-- summary; story_runs holds per-story detail.
```

Oracle's `phases.status = 'awaiting_review'` for the `implementation` phase fires once **all** non-blocked story PRs are merged (or the user manually closes the phase from the UI with some stories blocked).

## Backend file changes (rough map)

| File | Change |
|---|---|
| `backend/services/bmad.js` | `buildSystemPrompt`: load `_shared/oracle-autonomy.md` instead of singularity SKILL.md. `buildPhasePrompt`: phase→skill mapping table. New `buildStoryPrompt(storyRun)` for dev-loop. |
| `backend/services/scheduler.js` | **New** — story-loop scheduler (pick next ready story, spawn dev subprocess, parse sentinel, transition state). |
| `backend/services/git-workspace.js` | **New** — clone repo into per-project workspace, manage `story/<id>-<slug>` branches. |
| `backend/services/ephemeral-env.js` | **New** — on PR open, trigger Azure Container Apps revision (or Vercel preview); post URL back to PR + Slack. |
| `backend/db.js` | Add `story_runs` table + queries. |
| `backend/routes/phases.js` | `implementation` phase becomes special-case: 2-stage state machine (stories → dev loop). New endpoints: `GET /story-runs`, `POST /story-runs/:id/cancel`, `POST /story-runs/:id/retry`. |
| `frontend/src/pages/Pipeline.jsx` | New `ImplementationPhasePanel` component showing per-story progress, PR links, preview env URLs, retry/cancel buttons. |
| `bmad-template/` | Replace with `oracle-bmad-skills/skills/` (this repo) at project creation. |

## Forbidden-pattern check (CI)

Add to backend test suite or CI:

```bash
grep -rE "Ask (the user|clarifying)|Confirm understanding|Interactive Q&A|Ready to proceed|Shall I (continue|proceed)" \
  bmad-template/skills/ --include="SKILL.md" | grep -v _shared

# Must exit non-zero (zero matches) for CI to pass.
```

## Output post-processing

The backend rejects skill output that contains:

- Lines ending in `?` outside `[NEEDS INPUT: ...]` markers, code blocks, and quotes
- Literal `[A]/[E]/[S]/[R]`
- The strings "Ready to proceed", "Shall I continue", "Shall I proceed"

On rejection: phase status → `failed`, reviewer sees error with offending line. Re-run reuses the same conversation context with a corrective system message.

## Migration from `the-bmad-singularity`

| Today | After migration |
|---|---|
| `bmad-template/skills/bmad-singularity/SKILL.md` (~2K lines, monolithic) | `bmad-template/skills/<role>/SKILL.md` (per-role, ~200 lines each) |
| `buildSystemPrompt` inlines singularity SKILL.md | `buildSystemPrompt` inlines `_shared/oracle-autonomy.md` (~150 lines) |
| `buildPhasePrompt` injects workflow file | Same — workflow files still live in `_bmad/` and get injected |
| Each phase = full singularity skill loaded | Each phase = autonomy contract + role skill (model loads role skill via Claude Code's progressive disclosure) |
| One Claude run per phase | Same for phases 1-3; phase 4 has 1 + N runs (1 scrum-master + N developers) |

Expected token reduction per phase: **40-70%** on the system prompt (autonomy contract is ~5x smaller than singularity), plus another 10-30% on user prompt because role skills load their own templates lazily instead of having them inlined.

## Claude model selection

| Phase | Model | Why |
|---|---|---|
| intent, analysis, planning, solutioning | `claude-opus-4-7` (best reasoning) | Cross-phase coherence matters more than per-token cost |
| implementation: scrum-master | `claude-sonnet-4-6` | Story breakdown is structured; Sonnet is plenty |
| implementation: developer (per story) | `claude-opus-4-7` | Code quality + autonomous test loop benefits from top-tier reasoning |

All configurable via `settings.claude_model` per project.

## End-to-end happy path

```
1. User creates project, sets repo URL, runs intent phase
2. Approves intent → analysis → approves brief
3. → planning (PRD + UX in parallel) → approves both
4. → solutioning → approves architecture
5. → implementation:
   5a. scrum-master generates 14 stories → reviewer approves
   5b. scheduler picks 2 stories with no deps, spawns 2 developer subprocesses
       Each: branch → code → test gate → PR
   5c. PR open → ephemeral env deploys → Slack notifies reviewer with URL
   5d. Reviewer tests on env, approves PR → merge → ephemeral env tears down
   5e. Scheduler picks next 2 ready stories. Repeat until all stories merged.
6. Phase status = approved. Project complete.
```

Reviewer total interactions: 5 phase gates + N PR reviews. Everything else is autonomous.
