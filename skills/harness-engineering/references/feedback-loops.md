# Feedback Loops for Agent-First Systems

## The core principle

**Every vague goal must become a measurable CI gate.**

Agents can't act on aspirational statements. They need boolean assertions: pass or fail.

---

## Converting goals to gates

| Vague goal | Measurable gate | Implementation |
|---|---|---|
| Fast startup | `startup_time < 800ms` | Integration test that times service boot |
| Good test coverage | `coverage >= 80%` | `pytest --cov` with coverage gate |
| Clean architecture | No layer violations | Structural linter in CI |
| Reliable API | `p95 latency < 200ms` | Load test in CI with percentile assertion |
| Up-to-date docs | No stale doc references | Background scan + CI check |
| Small modules | Max 400 lines per file | File size linter |
| No security issues | 0 high/critical vulns | `pip audit` or `npm audit` in CI |

---

## Feedback loop patterns

### Pattern 1: The tight loop (local)

```
Agent writes code
  → Pre-commit hook runs (< 5 seconds)
  → Immediate feedback with fix instructions
  → Agent corrects before commit
```

Best for: Layer violations, naming conventions, file size, format issues.

### Pattern 2: The CI loop (per PR)

```
Agent opens PR
  → Full CI suite runs (< 5 minutes ideally)
  → Structured JSON report uploaded as artifact
  → Agent reads report, fixes failures, pushes new commit
```

Best for: Test failures, coverage gates, integration tests, security scans.

### Pattern 3: The observability loop (post-deploy)

```
Agent deploys change
  → Agent queries logs/metrics
  → Compares against baseline assertions
  → If regression: agent diagnoses, opens fix PR
```

Best for: Performance regressions, runtime errors, behavioral changes.

---

## Execution plan template

Store at `docs/execution-plans/template.md` and reference from AGENTS.md.

```markdown
# Execution Plan: [Task name]

**Status**: DRAFT | APPROVED | IN_PROGRESS | DONE
**Created**: [date]
**Approved by**: [human name or "pending"]

## Objective
[One paragraph. What does done look like?]

## Approach
[How will this be implemented? Key technical decisions.]

## Files to create/modify
| File | Action | Layer | Notes |
|------|--------|-------|-------|
| src/service/x.py | create | service | New handler |
| src/types/x.py | create | types | New schema |
| tests/test_x.py | create | - | Cover happy + error paths |

## Layer compliance check
- [ ] No upward layer imports
- [ ] All new files in correct layer directory
- [ ] Naming conventions followed

## Definition of done
- [ ] All tests pass
- [ ] Coverage gate maintained
- [ ] Linter clean
- [ ] Startup time assertion still passes
- [ ] Relevant docs updated in same PR

## Risks / unknowns
[What could go wrong? What needs clarification?]
```

---

## Structural tests (beyond unit tests)

Structural tests validate the *shape* of the codebase, not just behavior.

```python
# tests/structural/test_architecture.py

def test_no_circular_imports():
    """Circular imports cause unpredictable behavior for agents."""
    import importlib
    import sys
    # Walk all modules and check for cycles
    # ...

def test_all_public_functions_have_tests():
    """Every public function in src/ must have a test."""
    import ast, pathlib
    
    src_functions = set()
    test_functions = set()
    
    for f in pathlib.Path("src").rglob("*.py"):
        tree = ast.parse(f.read_text())
        for node in ast.walk(tree):
            if isinstance(node, ast.FunctionDef) and not node.name.startswith("_"):
                src_functions.add(f"{f.stem}.{node.name}")
    
    for f in pathlib.Path("tests").rglob("test_*.py"):
        tree = ast.parse(f.read_text())
        for node in ast.walk(tree):
            if isinstance(node, ast.FunctionDef) and node.name.startswith("test_"):
                # Extract what's being tested from name: test_calculate_refund → calculate_refund
                tested = node.name.replace("test_", "")
                test_functions.add(tested)
    
    untested = [f for f in src_functions if f.split(".")[1] not in test_functions]
    assert not untested, f"Untested public functions:\n" + "\n".join(untested)

def test_docs_reference_existing_code():
    """Docs should not reference modules or functions that no longer exist."""
    import pathlib, re
    
    all_modules = {f.stem for f in pathlib.Path("src").rglob("*.py")}
    violations = []
    
    for doc in pathlib.Path("docs").rglob("*.md"):
        content = doc.read_text()
        # Find all src/ references in docs
        refs = re.findall(r'src/\w+/(\w+)\.py', content)
        for ref in refs:
            if ref not in all_modules:
                violations.append(f"{doc}: references non-existent module '{ref}'")
    
    assert not violations, "Stale doc references:\n" + "\n".join(violations)
```

---

## Performance gates

```python
# tests/performance/test_startup.py
import subprocess, time, requests, pytest

def test_service_starts_under_800ms():
    start = time.time()
    proc = subprocess.Popen(["python", "-m", "src.runtime.main"])
    
    # Poll until healthy
    for _ in range(20):  # max 2 seconds
        try:
            r = requests.get("http://localhost:8000/health", timeout=0.1)
            if r.status_code == 200:
                elapsed = time.time() - start
                proc.terminate()
                assert elapsed < 0.8, \
                    f"STARTUP_TOO_SLOW: {elapsed:.2f}s (limit: 0.8s)\n" \
                    f"Fix: Profile startup with py-spy. Common causes: eager imports, sync DB init.\n" \
                    f"See: docs/quality.md#startup-performance"
                return
        except:
            time.sleep(0.1)
    
    proc.terminate()
    pytest.fail("Service did not start within 2 seconds")
```
