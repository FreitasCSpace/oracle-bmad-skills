# Oracle BMAD Skills — Repo Instructions

This repository contains the **autonomous BMAD skills** consumed by the Oracle pipeline (`carespace-bmad_workflow`). Each skill is a Claude Code skill that runs as part of an automated phase, with no human-in-the-loop except at Oracle's phase gates.

## Hard rules for editing skills

1. **Every role skill must reference `_shared/oracle-autonomy.md`** at the top. That file is the authoritative behavior contract — never inline its rules; always link.
2. **No interactive prompts in skill bodies.** No "Ask the user...", no "Confirm understanding", no example interactions that show a question→answer dialog. If a skill needs information it doesn't have, it must emit `[NEEDS INPUT: <question>]` and proceed.
3. **Status updates only, never questions.** Skills may print one-line status updates; they may not pause for input.
4. **`SKILL.md` stays under 5K tokens.** Push detail to `REFERENCE.md`, `resources/`, `templates/`.
5. **Examples must show autonomous runs.** If you keep an "Example" block, show the skill self-eliciting and emitting `[NEEDS INPUT]` — not a Q&A.

## Repository structure

```
oracle-bmad-skills/
├── README.md                # User-facing
├── CLAUDE.md                # This file
├── UPSTREAM.md              # Upstream pin + reapply procedure
├── INTEGRATION.md           # How Oracle backend invokes these skills
├── LICENSE
└── skills/
    ├── _shared/oracle-autonomy.md    # THE autonomy contract
    ├── shared/                       # Upstream helpers (touch sparingly)
    ├── <role>/SKILL.md               # < 5K tokens, references autonomy contract
    ├── <role>/REFERENCE.md           # Detailed reference
    ├── <role>/templates/             # Document templates with {{vars}}
    ├── <role>/resources/             # Reference data
    └── <role>/scripts/               # Executable utilities
```

## When making changes

| Task | Approach |
|---|---|
| Edit a role's behavior | Edit `skills/<role>/SKILL.md`. If autonomy-related, edit `_shared/oracle-autonomy.md` instead so all skills inherit. |
| Add a new role | Use `skills/builder/scripts/scaffold-skill.sh`. Then add the autonomy preamble. |
| Pull upstream changes | See `UPSTREAM.md` — never blind-merge; the autonomy contract gets stripped by upstream patterns. |
| Change Oracle integration | Edit `INTEGRATION.md` AND the corresponding code in `carespace-bmad_workflow/backend/services/bmad.js`. |

## Common commands

```bash
# Validate a skill's YAML frontmatter
./skills/builder/scripts/validate-skill.sh skills/<role>/SKILL.md

# Scaffold a new skill (then add autonomy preamble manually)
./skills/builder/scripts/scaffold-skill.sh new-skill-name

# Search for any forbidden interactive pattern (should return zero hits)
grep -rE "Ask (the user|clarifying)|Confirm understanding|Interactive Q&A" skills/ --include="SKILL.md" | grep -v _shared
```

## Forbidden patterns (CI should grep for these)

- `Ask the user`
- `Ask clarifying questions`
- `Confirm understanding`
- `Interactive Q&A`
- `User: /` followed by `Agent:` (interactive example dialogs)

If you find these in a `SKILL.md` (excluding `_shared/oracle-autonomy.md` which documents what NOT to do), fix it.
