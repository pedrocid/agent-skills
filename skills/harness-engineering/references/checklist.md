# Harness Readiness Checklist

Use this to audit any project — new or existing. Score each item and identify the highest-priority gaps.

## How to score
- ✅ **Done** — Exists and works
- ⚠️ **Partial** — Exists but incomplete or not enforced
- ❌ **Missing** — Doesn't exist
- N/A — Not applicable to this project

---

## Pillar 1: Architecture Enforcement

| # | Check | Status | Notes |
|---|---|---|---|
| 1.1 | Dependency layers are explicitly defined and documented | | |
| 1.2 | Layer violations are caught by automated tests or linters | | |
| 1.3 | No circular dependencies (verified mechanically) | | |
| 1.4 | File/module size limits enforced | | |
| 1.5 | Naming conventions enforced by linter | | |
| 1.6 | Structural tests run in CI (not just unit tests) | | |

**Pillar 1 score: ___ / 6**

---

## Pillar 2: Knowledge Base

| # | Check | Status | Notes |
|---|---|---|---|
| 2.1 | AGENTS.md exists and is under 150 lines | | |
| 2.2 | AGENTS.md acts as index (not content dump) | | |
| 2.3 | docs/architecture.md exists with layer map | | |
| 2.4 | Design docs exist for major features | | |
| 2.5 | docs/quality.md or equivalent tracks known gaps | | |
| 2.6 | Docs are versioned alongside code | | |
| 2.7 | Stale doc detection exists (manual or automated) | | |

**Pillar 2 score: ___ / 7**

---

## Pillar 3: Feedback Loops

| # | Check | Status | Notes |
|---|---|---|---|
| 3.1 | Linter error messages include remediation instructions | | |
| 3.2 | CI runs on every PR and blocks on failure | | |
| 3.3 | CI output is structured (parseable by agents) | | |
| 3.4 | Vague goals have been converted to measurable CI gates | | |
| 3.5 | Test names are descriptive enough to be self-documenting | | |
| 3.6 | Pre-commit hooks exist for fast local feedback | | |

**Pillar 3 score: ___ / 6**

---

## Pillar 4: Observability

| # | Check | Status | Notes |
|---|---|---|---|
| 4.1 | Structured logging in place (JSON or equivalent) | | |
| 4.2 | Logs are queryable by agents | | |
| 4.3 | Health check endpoints exist | | |
| 4.4 | Agent can verify runtime behavior (not just code correctness) | | |
| 4.5 | UI changes have automated visual verification (if applicable) | | |
| 4.6 | Performance assertions exist (startup time, latency, etc.) | | |

**Pillar 4 score: ___ / 6**

---

## Pillar 5: Planning Separation

| # | Check | Status | Notes |
|---|---|---|---|
| 5.1 | Agents write plans before writing code | | |
| 5.2 | Plans are reviewed by a human before execution | | |
| 5.3 | Plans are stored in the repo (docs/execution-plans/) | | |
| 5.4 | Plans include: files changed, layers touched, definition of done | | |
| 5.5 | Completed plans are archived | | |

**Pillar 5 score: ___ / 5**

---

## Summary

| Pillar | Score | Priority |
|---|---|---|
| 1. Architecture enforcement | / 6 | |
| 2. Knowledge base | / 7 | |
| 3. Feedback loops | / 6 | |
| 4. Observability | / 6 | |
| 5. Planning separation | / 5 | |
| **Total** | **/ 30** | |

## Recommended priority order

If starting from a low score, work in this order:

1. **Pillar 1** — Architecture enforcement. Without this, every agent PR introduces drift.
2. **Pillar 5** — Planning separation. Immediately improves quality with zero tooling.
3. **Pillar 2** — Knowledge base. Gives agents a map of the territory.
4. **Pillar 3** — Feedback loops. Converts documentation into enforcement.
5. **Pillar 4** — Observability. Enables agent self-verification, highest effort.
