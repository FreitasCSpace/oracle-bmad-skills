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
| Dev/QA loop | Generic developer skill | Story-loop semantics: branch → implement → test gate → commit → emit `[STORY-DONE]` |
| New skills | — | `qa/`, `po-validator/` |

The skills retain the upstream **token-optimization** (helper-pattern, progressive disclosure via SKILL.md → REFERENCE.md → resources/).

## Layout

```
skills/
├── _shared/
│   └── oracle-autonomy.md       ← THE autonomy contract; every skill references it
├── shared/                      ← upstream helpers (unchanged)
├── business-analyst/            ← Phase 1: brief
├── product-manager/             ← Phase 2: PRD
├── system-architect/            ← Phase 3: architecture
├── ux-designer/                 ← Phase 3: UX spec
├── scrum-master/                ← Phase 4: stories
├── po-validator/                ← Phase 4.5: implementation readiness
├── developer/                   ← Phase 5: per-story implementation (story-loop)
├── qa/                          ← Phase 6: review + regression gate
├── creative-intelligence/       ← Cross-phase research/brainstorming
├── bmad-orchestrator/           ← Pipeline coordinator
└── builder/                     ← Meta: scaffold new skills
```

## Phase → skill mapping (Oracle)

| Oracle phase | Skill | Output |
|---|---|---|
| `intent` | `creative-intelligence` | `intent.json` |
| `brief` | `business-analyst` | `docs/brief.md` |
| `prd` | `product-manager` | `docs/prd.md` |
| `architecture` | `system-architect` | `docs/architecture.md` |
| `ux-spec` | `ux-designer` | `docs/ux-spec.md` |
| `stories` | `scrum-master` | `docs/stories/*.md` |
| `po-validation` | `po-validator` | `docs/po-validation.md` |
| `dev` | `developer` (per story) | code commits + PR per story |
| `qa` | `qa` | `docs/qa-report.md`, gate decision |

See [INTEGRATION.md](./INTEGRATION.md) for the exact prompt structure used by `carespace-bmad_workflow/backend/services/bmad.js`.

## Upstream tracking

See [UPSTREAM.md](./UPSTREAM.md) for the pinned upstream commit and the delta-reapply procedure.

## License

MIT — same as upstream. Original BMAD methodology © BMAD Code Organization.
