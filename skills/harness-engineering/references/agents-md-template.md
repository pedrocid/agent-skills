# AGENTS.md Template

This is an annotated template. When generating an AGENTS.md for a user:
1. Replace all `[PLACEHOLDER]` sections with project-specific content
2. Keep the final file under 150 lines
3. Every section should point to a deeper doc — never put content here
4. Delete these annotation comments before delivering

---

## Template

```markdown
# AGENTS.md

> This file is the entry point for any agent working in this codebase.
> It is an INDEX — not documentation. Follow the links for detail.
> Keep this file under 150 lines.

## What this project does
[2-3 sentences. What problem does it solve? Who uses it?]

## Layer map
Dependencies flow strictly in this direction — never backwards:

[Types] → [Config] → [Repository] → [Service] → [Runtime] → [UI]

Or for your project:
[LAYER_1] → [LAYER_2] → [LAYER_3]

Violations are caught by CI. See docs/architecture.md for the full map.

## Key conventions
- [Convention 1, e.g.: "All logging uses structured JSON: logger.info({"event": "...", "data": {...}})"]
- [Convention 2, e.g.: "Schema names end in Schema, e.g. UserSchema"]
- [Convention 3, e.g.: "All async functions are suffixed with _async"]
- Linter enforces all of the above. Error messages include fix instructions.

## What NOT to do
- Never import from a higher layer into a lower one
- Never add a new package without updating docs/dependencies.md
- Never write code before writing a plan in docs/execution-plans/
- Never edit AGENTS.md directly — open a PR if it needs updating

## Deeper docs
- Architecture map and layer boundaries → docs/architecture.md
- Design docs per feature → docs/design/
- Current task plan → docs/execution-plans/current.md
- Past plans (for context) → docs/execution-plans/archive/
- Known quality gaps → docs/quality.md
- Core beliefs and operating principles → docs/beliefs.md
- Dependency manifest → docs/dependencies.md

## Before starting any task
1. Read docs/execution-plans/current.md if it exists
2. Write a plan and wait for human approval
3. Run linters locally before opening a PR
4. Verify runtime behavior using the observability stack (see docs/observability.md)

## CI
- All PRs must pass: linter, structural tests, unit tests, coverage gate
- Failing CI = do not merge, diagnose from CI output
- CI output is structured JSON — parse it to understand failures

## Getting help
- If stuck, check docs/design/ for the relevant feature
- If a rule seems wrong, open a PR to docs/ with a proposed change — don't work around it
```

---

## docs/ directory structure to generate alongside AGENTS.md

```
docs/
├── architecture.md        # Layer map, domain boundaries, key decisions
├── beliefs.md             # Core operating principles for the agent
├── quality.md             # Domain grades, known gaps, what needs attention
├── dependencies.md        # Approved external packages and why
├── observability.md       # How to query logs/metrics, health check URLs
├── design/
│   └── [feature-name].md  # One file per major feature
└── execution-plans/
    ├── current.md         # Active task plan (agent writes, human approves)
    └── archive/           # Completed plans for reference
```

## docs/architecture.md skeleton

```markdown
# Architecture

## Purpose
[One paragraph on what this system does]

## Layer map

```
[LAYER_1]: [description, e.g. "Pure types and interfaces. No logic."]
     ↓
[LAYER_2]: [description]
     ↓
[LAYER_3]: [description]
```

## Domain map
| Domain | Layer | Description | Owner |
|---|---|---|---|
| [domain] | [layer] | [what it does] | [team/person] |

## Key decisions
- [Decision 1]: [why it was made]
- [Decision 2]: [why it was made]

## What to read next
- Detailed design per feature → docs/design/
- Quality status → docs/quality.md
```

## docs/beliefs.md skeleton

```markdown
# Core Beliefs

These are non-negotiable operating principles. When in doubt, follow these.

1. **The harness is the product.** Time spent on constraints and enforcement compounds.
2. **Errors should teach.** Every failure message must include a fix.
3. **Plans before code.** Never write a line of code without an approved plan.
4. **Layers are sacred.** A layer violation is never acceptable, even for speed.
5. **Docs decay.** If you change behavior, update the relevant doc in the same PR.
```
