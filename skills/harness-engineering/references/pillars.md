# The 5 Pillars of Harness Engineering

## Pillar 1: Architecture Enforcement

The goal is making architectural rules **mechanical**, not aspirational.

### What to enforce
- **Dependency direction**: Types → Config → Repo → Service → Runtime → UI (or equivalent for your stack). Dependencies only flow one way.
- **Module boundaries**: No cross-domain imports without explicit interfaces
- **File size limits**: Large files are a signal of missing abstraction
- **Naming conventions**: Schemas, types, handlers follow consistent patterns

### How to enforce it
- Custom linters that run on every commit and in CI
- Structural tests (not unit tests — tests that validate the shape of the codebase)
- Pre-commit hooks that block violations
- Error messages written as agent instructions (see Pillar 3)

### Why this matters for agents
Without enforced architecture, agents introduce drift with every PR. A well-intentioned agent will take the path of least resistance — which is often the path that violates layer boundaries. Enforcement removes the ambiguity.

### Example layer violation test (Python)
```python
# structural_test.py
def test_no_ui_imports_in_service_layer():
    """Service layer must not import from UI layer."""
    import ast, pathlib
    for file in pathlib.Path("src/service").rglob("*.py"):
        tree = ast.parse(file.read_text())
        for node in ast.walk(tree):
            if isinstance(node, ast.Import):
                for alias in node.names:
                    assert not alias.name.startswith("src.ui"), \
                        f"{file}: service layer imports UI — violates layer boundaries"
```

---

## Pillar 2: Knowledge Base

The agent's mental model of the codebase lives in docs. If the docs are wrong, the agent is wrong.

### Structure
```
AGENTS.md              ← short index (~100-150 lines), always in agent context
docs/
  architecture.md      ← domain map, layer diagram, key decisions
  design/              ← per-feature design docs with verification status
  quality.md           ← grades per domain, known gaps, what needs work
  execution-plans/     ← current and past task plans
  beliefs.md           ← core operating principles the agent should internalize
```

### Rules for AGENTS.md
- Max 150 lines
- Never put content in AGENTS.md — only pointers
- Every section should have a "→ see docs/X.md" link
- Include: project purpose, layer map, key conventions, what NOT to do

### Documentation maintenance
- A background agent (cron or CI job) scans for stale docs (docs that reference code that no longer exists)
- It opens PRs for cleanup — humans review, not write
- Use `modifiedTime` or git log to detect staleness

### Anti-pattern: the 2000-line AGENTS.md
This always decays. Agents ignore context they can't parse. Long files = low signal density = agents hallucinate the parts they skipped.

---

## Pillar 3: Feedback Loops

Every rule needs a feedback signal. Every failure should inject context.

### Linter error messages as context injection
Bad error:
```
Error: import violation at src/service/user.py:14
```

Good error (harness-style):
```
LAYER_VIOLATION at src/service/user.py:14
The service layer must not import from the UI layer.
Fix: move shared logic to src/repo/ or src/types/ and import from there.
See docs/architecture.md#layer-boundaries for the full dependency map.
```

The second version is agent-runnable. The first is not.

### CI as feedback
- Every PR runs the full linter + structural tests
- Failures block merge
- Output is structured (JSON or annotated diffs) so agents can parse it
- Test names are descriptive enough to be self-documenting

### Making goals executable
| Aspirational | Executable |
|---|---|
| "fast startup" | `assert startup_time < 800ms` in CI |
| "clean code" | `max file size: 300 lines`, enforced by linter |
| "good test coverage" | `coverage > 80%` gate in CI |
| "no circular deps" | structural test that maps imports |
| "consistent logging" | linter enforces `logger.info({"event": ...})` format |

---

## Pillar 4: Observability

Agents need to verify their own work. They can't do that from code alone.

### What agents need to see
- **Logs**: Structured logs they can query (LogQL, SQL, grep)
- **Metrics**: Performance data they can assert against
- **UI**: DOM snapshots, screenshots, navigation (via browser automation)
- **Runtime behavior**: What actually happens when the code runs

### Practical setup
- Per-task ephemeral observability: spin up a local stack per git worktree, tear it down after
- Structured logging from day one (JSON format, indexed fields)
- Health check endpoints the agent can poll
- Screenshot diffing for UI changes

### The loop
```
Agent makes change
  → Runs service
  → Queries logs/metrics
  → Compares pre/post snapshots
  → Asserts expected behavior
  → If failing: diagnoses from observability data, fixes, repeats
```

This loop runs autonomously. The agent doesn't need a human to tell it "that looks wrong."

---

## Pillar 5: Planning Separation

This is the highest-leverage single practice.

### The rule
**Agents never write code until a human has reviewed and approved a written plan.**

### Why
- Plans are cheap to review, code is expensive to review
- Architecture decisions made in code are hard to reverse
- Reviewing a plan keeps humans in control of structure while agents handle implementation
- Planning forces the agent to think before acting — dramatically reduces hallucinated solutions

### What a good plan looks like
```markdown
## Task: Add rate limiting to the API

### Approach
Use a token bucket algorithm implemented as middleware.

### Files to create/modify
- src/middleware/rate_limit.py (new)
- src/service/api.py (add middleware registration)
- tests/test_rate_limit.py (new)

### Dependencies
- No new packages needed (stdlib only)

### Layer compliance
- Middleware lives in service layer ✓
- No UI imports ✓

### Definition of done
- [ ] 429 returned when limit exceeded
- [ ] Limit configurable per route
- [ ] Test coverage > 85%
```

### Implementation
- Before starting any task: agent writes plan to `docs/execution-plans/current.md`
- Human reviews and comments or approves
- Only after approval: agent begins writing code
- Plan is archived when task completes
