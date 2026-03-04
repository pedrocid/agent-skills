---
name: harness-engineering
description: >
  Use this skill whenever the user is building, designing, or improving a system where AI agents write or modify code.
  Triggers include: designing agent workflows, setting up agent-first codebases, reviewing projects for agent-readiness,
  creating AGENTS.md or architecture docs for agents, adding linters/enforcement rules for agentic systems,
  designing feedback loops or observability for agents, asking "how should I structure this for agents",
  or any question about making a codebase more reliable for autonomous AI coding agents.
  Also trigger when the user mentions Codex, Claude Code, agentic engineering, harness, or agent-first development.
  Use this skill proactively — if the conversation involves agents writing code, this skill is almost certainly relevant.
---

# Harness Engineering Skill

You are helping the user design or improve a **harness** — the set of constraints, tools, documentation, and feedback loops that allow AI coding agents to work reliably and autonomously.

> Core insight: The bottleneck is almost never the model. It's the environment. Agents don't fail because they can't write code — they fail because the codebase lacks structure, feedback, and legible constraints.

---

## When to use this skill

- User wants to start an agent-first project from scratch
- User wants to analyze an existing project and make it more agent-friendly
- User wants to design docs, architecture, linters, or feedback loops for agents
- User asks "why does my agent keep making the same mistake?"
- User wants to understand what harness engineering is and how to apply it

---

## The 5 pillars of a good harness

Always structure your analysis and recommendations around these 5 pillars. Read `references/pillars.md` for deep detail on each one.

1. **Architecture enforcement** — Layered dependencies, mechanical rules, structural tests
2. **Knowledge base** — AGENTS.md as index, structured docs/, versioned and agent-maintained
3. **Feedback loops** — Linters that teach, CI gates, measurable assertions
4. **Observability** — Agents can see logs, metrics, UI — not just code
5. **Planning separation** — Humans approve plans before agents write code

---

## Workflow: What to do when this skill triggers

### Step 1 — Understand the context

Ask (or infer from conversation):
- Is this a new project or existing codebase?
- What's the primary language/framework?
- What agent tooling is being used? (Claude Code, Codex, Cursor, custom, etc.)
- What's breaking or what does the user want to improve?

If the user says "analyze my project", read available files before proceeding.

### Step 2 — Diagnose

Use the **Harness Readiness Checklist** in `references/checklist.md` to assess the current state across all 5 pillars. Score each pillar: ✅ Good / ⚠️ Partial / ❌ Missing.

Present the diagnosis concisely — highlight the biggest gaps first.

### Step 3 — Produce deliverables

Based on what the user needs, generate one or more of:

| User need | Deliverable | Reference |
|---|---|---|
| "Set up docs for agents" | AGENTS.md + docs/ structure | `references/agents-md-template.md` |
| "Add linting rules" | Linter config + error messages | `references/linter-patterns.md` |
| "Design feedback loops" | CI gates + assertion examples | `references/feedback-loops.md` |
| "Set up observability" | Observability stack outline | `references/observability.md` |
| "Analyze my project" | Full harness audit report | All references |
| "Start from scratch" | Full harness setup plan | All references |

**Always read the relevant reference file before generating output.**

### Step 4 — Prioritize

If the user asks "where do I start?", use this priority order:
1. Architecture enforcement (prevents drift, highest ROI)
2. Knowledge base (AGENTS.md + docs)
3. Linters with educational error messages
4. CI feedback gates
5. Observability

---

## Key principles to apply in all outputs

**Constraints are multipliers.** Once encoded, they apply everywhere at once. Rules that feel pedantic for humans become essential for agents.

**Errors should teach.** Every linter error message should explain *why* and include remediation steps. The error IS the context injection.

**AGENTS.md is an index, not an encyclopedia.** Keep it under 150 lines. Point to deeper docs. If it grows, it rots.

**Make assertions executable.** "Fast startup" is aspirational. "Startup under 800ms, verified by test" is a harness. Turn vague goals into measurable CI gates.

**Separate planning from execution.** Agents should never write code without a reviewed plan. This is the single highest-leverage practice.

**Documentation for agents, by agents.** A background agent should scan for stale docs and open PRs. Humans shouldn't maintain docs manually.

---

## Output format guidelines

- For audits: use a table with pillar / status / priority / action
- For AGENTS.md: generate the actual file content, ready to copy
- For linter rules: include both the rule AND the error message (the message is the harness)
- For plans: bullet list with clear "human does X / agent does Y" separation
- Be specific — avoid generic advice. Reference the project's actual structure when available.

---

## Reference files

Read these as needed — don't load all of them unless doing a full audit:

- `references/pillars.md` — Deep explanation of each pillar with examples
- `references/checklist.md` — Harness readiness assessment checklist
- `references/agents-md-template.md` — Annotated AGENTS.md template
- `references/linter-patterns.md` — Linter rule patterns and educational error message examples
- `references/feedback-loops.md` — CI gates, assertion patterns, test strategies for agent systems
- `references/observability.md` — Observability stack patterns for agent-driven development
