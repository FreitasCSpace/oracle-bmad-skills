# Oracle BMAD Skills — Activation Guide

These skills are invoked by the **Oracle backend** (`carespace-bmad_workflow/backend/services/bmad.js`) — not by user chat. Each Oracle phase maps to exactly one skill, executed as a Claude CLI subprocess with the autonomy contract (`_shared/oracle-autonomy.md`) in effect.

This file documents the phase-to-skill mapping for backend integration. For interactive use, see the upstream repo at https://github.com/aj-geddes/claude-code-bmad-skills.

## Phase → Skill Mapping

| Oracle phase | Skill | Output | Notes |
|---|---|---|---|
| `intent` | `creative-intelligence` | `intent.json` | Brainstorm + structure intent statement |
| `brief` | `business-analyst` | `docs/brief.md` | Product brief, 8-12 sections |
| `prd` | `product-manager` | `docs/prd.md` | FRs + NFRs + epics + traceability |
| `architecture` | `system-architect` | `docs/architecture.md` | Tech stack + components + NFR mapping |
| `ux-spec` | `ux-designer` | `docs/ux-spec.md` | Auto-skipped for API-only projects |
| `stories` | `scrum-master` | `docs/stories/*.md` | One file per story; each has test/build cmd |
| `po-validation` | `po-validator` | `docs/po-validation.md` | Implementation readiness report |
| `dev` | `developer` | code commits + per-story PR | Per-story invocation; `[STORY-DONE]` sentinel |
| `qa` | `qa` | `docs/qa-report.md` + gate decision | Pass / Changes-requested |

## Hard rules for every invocation

Every skill in this fork must:

1. Reference `_shared/oracle-autonomy.md` at the top of its `SKILL.md`
2. Never ask the user a question — emit `[NEEDS INPUT: <q>]` instead
3. Never show phase gates (`[A]/[E]/[S]/[R]`, "Ready to proceed?")
4. Never propose next steps — Oracle's UI handles transitions
5. Print one-line `[status]` updates for observability
6. Exit cleanly after the workflow completes

## Phase-handoff protocol

Each skill receives, via the user prompt assembled by Oracle:

- **Prior approved artifacts** — full content of upstream `docs/*.md` files
- **EXECUTION SCOPE block** — `PROJECT_ROOT`, output paths, project type (greenfield/brownfield), flags
- **Workflow file** (when applicable) — the BMAD workflow definition

The skill writes its primary artifact to the path given in EXECUTION SCOPE, plus `[status]` updates to stdout. Oracle:

1. Streams stdout to the browser via SSE
2. Detects completion when the skill exits cleanly
3. Sets `phases.status = awaiting_review`
4. Surfaces `[NEEDS INPUT]` markers in the review UI

## Project Levels (from upstream BMAD)

| Level | Scope | Required Docs | Auto-skipped phases |
|-------|-------|---------------|---------------------|
| 0 | Single atomic change | Tech Spec only | brief, ux-spec, stories |
| 1 | Small feature | Tech Spec | brief, ux-spec |
| 2 | Medium feature set | PRD + Architecture | (none) |
| 3 | Complex integration | PRD + Architecture | (none) |
| 4 | Enterprise expansion | PRD + Architecture | (none) |

Oracle's project-creation flow sets `project.level` based on the intent phase output. Phases marked auto-skipped are bypassed by the backend.

## Subagent Strategy

All skills use parallel subagents within their own Claude CLI subprocess context (1M token window on Opus 4.7). See `SUBAGENT-PATTERNS.md` for patterns. Subagents are spawned via Claude Code's `Task` tool — they do not constitute a separate Oracle phase.

## File Structure (per Oracle project)

```
<PROJECT_ROOT>/
├── bmad/
│   ├── config.yaml              # Project configuration
│   ├── context/                 # Shared subagent context
│   └── outputs/                 # Subagent outputs (per-section drafts)
├── docs/
│   ├── intent.json              # Phase: intent
│   ├── brief.md                 # Phase: brief
│   ├── prd.md                   # Phase: prd
│   ├── architecture.md          # Phase: architecture
│   ├── ux-spec.md               # Phase: ux-spec
│   ├── stories/<id>.md          # Phase: stories (one per story)
│   ├── po-validation.md         # Phase: po-validation
│   ├── qa-report.md             # Phase: qa
│   └── bmm-workflow-status.yaml # Tracked by all phases
├── .git/                        # Per-story branches: story/<id>-<slug>
└── (application code)           # Written by developer skill during dev phase
```

## Forbidden patterns (CI grep target)

```bash
grep -rE "Ask (the user|clarifying)|Confirm understanding|Interactive Q&A|Ready to proceed|Shall I (continue|proceed)" \
  skills/ --include="SKILL.md" | grep -v _shared
```

This must return zero hits before merging upstream changes.

## Integration Reference

Full backend integration spec: see [`../INTEGRATION.md`](../INTEGRATION.md).
