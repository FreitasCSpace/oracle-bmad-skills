# Upstream Tracking

## Origin

**Upstream:** https://github.com/aj-geddes/claude-code-bmad-skills
**Pinned commit:** `b5c6403847b32f0facc95943a1aa837c96de31af` (main, 2026-05-05)
**Forked:** 2026-05-05

## Why we forked

Upstream is interactive-by-design — every skill prompts the user for elicitation, clarification, and confirmation. The Oracle pipeline (`carespace-bmad_workflow`) needs the opposite: each phase runs as an autonomous Claude CLI subprocess with gates only at phase boundaries (UI Approve / Edit / Revise).

Forking — rather than wrapping with a preamble — keeps the autonomy rules baked into the skills themselves, so the model can't drift back to interactive patterns mid-run.

## Deltas from upstream

| Path | Change |
|---|---|
| `bmad-v6/` | **Deleted** — legacy reference, not used by Oracle |
| `docs/` | **Deleted** — GitHub Pages site, not relevant to Oracle |
| `install-v6.{sh,ps1}` | **Deleted** — Oracle installs skills via its own template-copy mechanism |
| `LEGACY-REMOVED.md`, `CONTRIBUTING.md` | **Deleted** — upstream-specific docs |
| `bmad-skills/` → `skills/` | **Renamed** — repo root simplified |
| `skills/_shared/oracle-autonomy.md` | **Added** — the autonomy contract every role references |
| `skills/<role>/SKILL.md` | **Modified** — autonomy preamble at top; "Interactive Q&A" → "4-pass internal elicitation"; "Ask clarifying questions" → "[NEEDS INPUT]" markers; interactive examples replaced with autonomous examples |
| `skills/qa/` | **Added** — review + regression gate skill (no upstream equivalent) |
| `skills/po-validator/` | **Added** — implementation readiness check (no upstream equivalent) |
| `skills/developer/SKILL.md` | **Extended** — story-loop semantics: branch-per-story, test gate, `[STORY-DONE]` sentinel |
| `README.md`, `CLAUDE.md` | **Rewritten** — Oracle-focused |
| `INTEGRATION.md` | **Added** — how `carespace-bmad_workflow/backend/services/bmad.js` invokes the skills |

## Reapplying upstream updates

Upstream is small and stable; expect ~1 update per quarter.

```bash
# 1. Add upstream remote (one-time)
git remote add upstream https://github.com/aj-geddes/claude-code-bmad-skills.git

# 2. Fetch and inspect
git fetch upstream main
git log --oneline pinned-commit..upstream/main

# 3. Cherry-pick or merge into a branch
git checkout -b sync-upstream-YYYYMMDD
git merge upstream/main         # expect conflicts in skills/<role>/SKILL.md

# 4. For each conflicted SKILL.md, re-apply the autonomy preamble + strip
#    any newly-introduced interactive patterns. Use this checklist:
grep -rE "Ask (the user|clarifying)|Confirm understanding|Interactive Q&A" skills/ --include="SKILL.md" | grep -v _shared
# (must return zero hits before merging)

# 5. Update the pinned commit at the top of this file.
```

## Decision log

- **2026-05-05** — Initial fork. Targeted `bmad-skills/` (the active distributable) over `bmad-v6/skills/` (upstream-marked legacy reference). Reason: upstream's CLAUDE.md states "all active development is in bmad-skills/"; the v6/ tree is unmaintained.
