# Oracle BMAD Skills

Autonomous BMAD v6 skills for the **Oracle** product-development pipeline (CareSpace BMAD Workflow).

A fork of [aj-geddes/claude-code-bmad-skills](https://github.com/aj-geddes/claude-code-bmad-skills), modified so each role-skill runs **fully autonomously** — no interactive Q&A, no clarifying questions, no per-step confirmation. Human gates live at phase boundaries in the Oracle UI; everything between is self-driven.

## What changed vs. upstream

| Concern | Upstream | Oracle fork |
|---|---|---|
| Elicitation | "Interactive Q&A with user" | 4-pass internal elicitation (Critique → Risks → Challenge → Alignment) |
| Unknowns | "Ask clarifying questions" | Inline `[NEEDS INPUT: <question>]` markers, document continues |
| Confirmation | "Confirm understanding at each step" | Status updates only; no pauses |
| Phase gates | Implicit, model-driven | Removed from skills — handled by Oracle UI (Approve / Edit / Revise) |
| Dev loop | Generic developer skill | Story-loop semantics: branch → implement → test gate → commit → PR → emit `[STORY-DONE]` |
| QA | — | **Not a skill.** PR review against an ephemeral preview env *is* the QA gate. |
| PO validation | Folded into orchestrator | Same — no separate skill |

The skills retain the upstream **token-optimization** (helper-pattern, progressive disclosure via SKILL.md → REFERENCE.md → resources/).

## Layout

```
skills/
├── _shared/
│   └── oracle-autonomy.md       ← THE autonomy contract; every skill references it
├── shared/                      ← upstream helpers (unchanged)
├── creative-intelligence/       ← intent (pre-BMAD, greenfield)
├── brownfield-intent/           ← intent (pre-BMAD, brownfield) — scans org repos
├── business-analyst/            ← BMAD Phase 1: Analysis
├── product-manager/             ← BMAD Phase 2: Planning
├── ux-designer/                 ← BMAD Phase 2 + 3 (cross-phase)
├── system-architect/            ← BMAD Phase 3: Solutioning
├── scrum-master/                ← BMAD Phase 4: Implementation (story breakdown)
├── developer/                   ← BMAD Phase 4: Implementation (per-story loop)
├── bmad-orchestrator/           ← Status reporter / fallback gate-check
└── builder/                     ← Meta: scaffold new skills
```

## Oracle phase → BMAD phase → skills

Oracle has 5 UI phases. The first (`intent`) is pre-BMAD context-gathering; the other four map 1:1 onto upstream BMAD phases.

| Oracle phase | BMAD | Skills run | Output |
|---|---|---|---|
| `intent` | (pre-BMAD) | creative-intelligence | `intent.json` |
| `analysis` | 1 | business-analyst | `docs/brief.md` |
| `planning` | 2 | product-manager + ux-designer | `docs/prd.md`, `docs/ux-spec.md` |
| `solutioning` | 3 | system-architect (+ ux-designer refines) | `docs/architecture.md` |
| `implementation` | 4 | scrum-master → developer (per-story loop) | `docs/stories/*.md`, code, per-story PRs |

The `implementation` phase has two internal stages:
1. **Story breakdown** — one `scrum-master` run produces all story files
2. **Per-story dev loop** — Oracle's scheduler invokes `developer` once per story, each on its own branch, each producing a PR. Each PR triggers an ephemeral preview env; human review against that env *is* the QA gate.

See [INTEGRATION.md](./INTEGRATION.md) for the exact prompt structure used by `carespace-bmad_workflow/backend/services/bmad.js`.

## Upstream tracking

See [UPSTREAM.md](./UPSTREAM.md) for the pinned upstream commit and the delta-reapply procedure.

## License

MIT — same as upstream. Original BMAD methodology © BMAD Code Organization.
