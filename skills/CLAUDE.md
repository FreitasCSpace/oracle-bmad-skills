# Oracle BMAD Skills — Activation Guide

These skills are invoked by the **Oracle backend** (`carespace-bmad_workflow/backend/services/bmad.js`) — not by user chat. Each Oracle phase maps to exactly one skill, executed as a Claude CLI subprocess with the autonomy contract (`_shared/oracle-autonomy.md`) in effect.

This file documents the phase-to-skill mapping for backend integration. For interactive use, see the upstream repo at https://github.com/aj-geddes/claude-code-bmad-skills.

## Oracle Phase → BMAD Phase → Skills

Oracle has **5 UI phases**. The first is pre-BMAD intent-gathering; the next four map 1:1 onto upstream BMAD's 4-phase model.

| Oracle phase | BMAD phase | Skills invoked | Output | Notes |
|---|---|---|---|---|
| `intent` (greenfield) | (pre-BMAD) | creative-intelligence | `feature-intent.json` | Brainstorm + structure intent; sets project level |
| `intent` (brownfield) | (pre-BMAD) | brownfield-intent | `feature-intent.json` | Scans org repos, identifies involved_repos, maps integration points |
| `analysis` | 1: Analysis | business-analyst | `docs/brief.md` | Product brief — 8-12 sections |
| `planning` | 2: Planning | product-manager, ux-designer | `docs/prd.md` + `docs/ux-spec.md` | UX-spec auto-skipped for API-only projects |
| `solutioning` | 3: Solutioning | system-architect (ux-designer refines) | `docs/architecture.md` | Tech stack + components + NFR mapping |
| `implementation` | 4: Implementation | scrum-master → developer (loop) | `docs/stories/*.md`, code, per-story PRs | Two-stage: stories first, then per-story dev loop |

The `implementation` phase is **not a single Claude run**. It has two internal stages, both autonomous:

1. **Story breakdown** — one `scrum-master` invocation produces all story files in `docs/stories/`. Each story declares `test_cmd` and `build_cmd`.
2. **Per-story dev loop** — Oracle's scheduler invokes `developer` once per story (concurrency-capped), each on branch `story/<id>-<slug>`. The skill writes code, runs the story's `test_cmd`, commits per logical unit, opens a PR, and emits `[STORY-DONE]` (or `[STORY-BLOCKED: <reason>]` after retries exhausted). Each PR triggers an ephemeral preview env; **human review against the preview env is the QA gate** — there is no separate `qa` skill.

PO validation is folded into `bmad-orchestrator` as a fallback gate-check; not a standalone skill.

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
│   ├── intent.json              # Oracle phase: intent
│   ├── brief.md                 # Oracle phase: analysis (BMAD 1)
│   ├── prd.md                   # Oracle phase: planning (BMAD 2)
│   ├── ux-spec.md               # Oracle phase: planning (BMAD 2)
│   ├── architecture.md          # Oracle phase: solutioning (BMAD 3)
│   ├── stories/<id>.md          # Oracle phase: implementation — stage 1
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
