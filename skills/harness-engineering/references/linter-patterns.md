# Linter Patterns for Agent-First Codebases

The key insight: **linter error messages are context injection for agents.**
A good error message makes the violation self-correcting.

---

## Anatomy of a harness-style error message

```
[RULE_ID] at [file]:[line]
[What the rule is]
[Why it exists]
Fix: [Concrete action to resolve]
See: [Link to relevant doc]
```

---

## Common rules and their harness-style error messages

### Layer violation

**Rule**: No imports from higher layers into lower layers.

```
LAYER_VIOLATION at src/repo/user.py:12
The repository layer must not import from the service layer.
Dependency direction: types → config → repo → service → runtime → ui
Fix: Extract shared logic to src/types/ or src/config/ and import from there.
See: docs/architecture.md#layer-boundaries
```

### Unstructured logging

**Rule**: All log calls must use structured format.

```
UNSTRUCTURED_LOG at src/service/auth.py:45
Log calls must use structured JSON format: logger.info({"event": "...", "data": {...}})
Unstructured logs cannot be queried by agents or monitoring systems.
Fix: Replace with logger.info({"event": "auth_attempt", "user_id": user.id, "result": "failed"})
See: docs/observability.md#logging-conventions
```

### Missing plan

**Rule**: A task plan must exist before code changes are made.

```
NO_EXECUTION_PLAN
No current execution plan found at docs/execution-plans/current.md
Agents must write and get human approval on a plan before writing code.
Fix: Create docs/execution-plans/current.md using the template in docs/execution-plans/template.md
     Then wait for human approval before continuing.
```

### File too large

**Rule**: Files over N lines signal missing abstraction.

```
FILE_TOO_LARGE at src/service/payment.py (847 lines, limit: 400)
Large files indicate missing abstractions and make agent context management harder.
Fix: Split into focused modules. Common patterns:
  - Extract helpers to src/service/payment_helpers.py
  - Extract types to src/types/payment.py
  - Extract validators to src/service/payment_validators.py
See: docs/architecture.md#module-size-conventions
```

### Missing test for new function

**Rule**: Every new public function must have a corresponding test.

```
MISSING_TEST for function 'calculate_refund' in src/service/payment.py
New public functions require a corresponding test in tests/service/test_payment.py
Fix: Add at least one test covering the happy path and one for the error case.
See: docs/quality.md#test-coverage-requirements
```

### Circular dependency

**Rule**: No circular imports between modules.

```
CIRCULAR_DEPENDENCY detected:
  src/service/user.py → src/repo/auth.py → src/service/user.py
Circular dependencies make the codebase unpredictable for agents.
Fix: Extract the shared dependency into a lower layer (types or config).
See: docs/architecture.md#avoiding-circular-deps
```

---

## Implementing linters by stack

### Python (with custom pylint or flake8 plugin)

```python
# linters/layer_check.py
import ast
import sys

LAYER_ORDER = ["types", "config", "repo", "service", "runtime", "ui"]

def get_layer(filepath):
    for layer in LAYER_ORDER:
        if f"/src/{layer}/" in filepath:
            return layer
    return None

def check_layer_violation(filepath, source):
    current_layer = get_layer(filepath)
    if not current_layer:
        return []
    
    current_idx = LAYER_ORDER.index(current_layer)
    violations = []
    
    tree = ast.parse(source)
    for node in ast.walk(tree):
        if isinstance(node, (ast.Import, ast.ImportFrom)):
            module = node.names[0].name if isinstance(node, ast.Import) else (node.module or "")
            for i, layer in enumerate(LAYER_ORDER):
                if f"src.{layer}" in module and i > current_idx:
                    violations.append({
                        "line": node.lineno,
                        "rule": "LAYER_VIOLATION",
                        "message": f"The {current_layer} layer must not import from the {layer} layer.\n"
                                   f"Dependency direction: {' → '.join(LAYER_ORDER)}\n"
                                   f"Fix: Extract shared logic to a lower layer.\n"
                                   f"See: docs/architecture.md#layer-boundaries"
                    })
    return violations
```

### TypeScript/JavaScript (with ESLint custom rule)

```javascript
// eslint-rules/layer-boundaries.js
module.exports = {
  meta: {
    type: "problem",
    docs: { description: "Enforce layer boundaries" },
    messages: {
      layerViolation: 
        "LAYER_VIOLATION: {{ currentLayer }} layer must not import from {{ importedLayer }} layer.\n" +
        "Dependency direction: types → config → repo → service → runtime → ui\n" +
        "Fix: Move shared logic to a lower layer.\n" +
        "See: docs/architecture.md#layer-boundaries"
    }
  },
  create(context) {
    const LAYER_ORDER = ["types", "config", "repo", "service", "runtime", "ui"];
    const filename = context.getFilename();
    const currentLayer = LAYER_ORDER.find(l => filename.includes(`/src/${l}/`));
    
    return {
      ImportDeclaration(node) {
        const importedLayer = LAYER_ORDER.find(l => node.source.value.includes(`/src/${l}/`));
        if (currentLayer && importedLayer) {
          if (LAYER_ORDER.indexOf(importedLayer) > LAYER_ORDER.indexOf(currentLayer)) {
            context.report({
              node,
              messageId: "layerViolation",
              data: { currentLayer, importedLayer }
            });
          }
        }
      }
    };
  }
};
```

### Generic (pre-commit hook)

```bash
#!/bin/bash
# .git/hooks/pre-commit

echo "Running harness checks..."

# Check for execution plan
if ! [ -f "docs/execution-plans/current.md" ]; then
  echo "NO_EXECUTION_PLAN"
  echo "No plan found at docs/execution-plans/current.md"
  echo "Fix: Write a plan and get human approval before committing code."
  echo "See: docs/execution-plans/template.md"
  exit 1
fi

# Check for oversized files
find src -name "*.py" -o -name "*.ts" | while read file; do
  lines=$(wc -l < "$file")
  if [ "$lines" -gt 400 ]; then
    echo "FILE_TOO_LARGE: $file ($lines lines, limit: 400)"
    echo "Fix: Split into focused modules. See docs/architecture.md#module-size-conventions"
    exit 1
  fi
done

echo "Harness checks passed."
```

---

## CI configuration example (GitHub Actions)

```yaml
# .github/workflows/harness.yml
name: Harness Checks

on: [pull_request]

jobs:
  harness:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Layer boundary check
        run: python linters/layer_check.py src/
        
      - name: File size check  
        run: |
          python -c "
          import pathlib
          violations = []
          for f in pathlib.Path('src').rglob('*.py'):
              lines = len(f.read_text().splitlines())
              if lines > 400:
                  violations.append(f'{f}: {lines} lines (limit: 400)')
          if violations:
              print('FILE_TOO_LARGE violations:')
              for v in violations: print(v)
              exit(1)
          "
          
      - name: Structured output for agent parsing
        run: python linters/generate_report.py --format json > ci-report.json
        
      - uses: actions/upload-artifact@v3
        with:
          name: ci-report
          path: ci-report.json
```
