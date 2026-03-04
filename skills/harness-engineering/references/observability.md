# Observability for Agent-Driven Development

## Why agents need observability

Agents can write code that passes all tests but still behaves incorrectly at runtime. Without observability, the agent has no way to verify its own work beyond "tests pass."

With observability, prompts like "the login flow should complete in under 300ms" become verifiable assertions the agent can check itself.

---

## Minimum viable observability stack

### For any project

| Component | Purpose | Lightweight option |
|---|---|---|
| Structured logging | Queryable event stream | JSON to stdout + grep/jq |
| Health endpoint | Liveness check | `GET /health` → `{"status": "ok"}` |
| Timing assertions | Performance gates | Middleware that logs duration |
| Error tracking | Agent can find runtime failures | Structured error logs with stack traces |

### For larger projects

| Component | Purpose | Options |
|---|---|---|
| Log aggregation | Query across time | Victoria Logs, Loki, CloudWatch |
| Metrics | Quantitative assertions | Victoria Metrics, Prometheus |
| Distributed tracing | Cross-service debugging | OpenTelemetry + Jaeger |
| UI snapshots | Visual regression detection | Playwright screenshots |

---

## Structured logging conventions

All log calls must be structured JSON. This makes logs queryable by agents.

### Python

```python
import logging
import json

class StructuredLogger:
    def __init__(self, name):
        self.logger = logging.getLogger(name)
    
    def info(self, event: str, **data):
        self.logger.info(json.dumps({"event": event, "level": "info", **data}))
    
    def error(self, event: str, **data):
        self.logger.error(json.dumps({"event": event, "level": "error", **data}))

# Usage
logger = StructuredLogger("auth")
logger.info("login_attempt", user_id=user.id, method="oauth", result="success")
logger.error("login_failed", user_id=user.id, reason="invalid_token", duration_ms=42)
```

### TypeScript

```typescript
const log = (event: string, data: Record<string, unknown> = {}) => {
  console.log(JSON.stringify({ event, timestamp: new Date().toISOString(), ...data }));
};

// Usage
log("request_received", { path: "/api/users", method: "GET", user_id: userId });
log("db_query", { table: "users", duration_ms: 12, rows_returned: 1 });
```

### Querying logs as an agent

With structured JSON logs, the agent can run:

```bash
# Find all errors in the last hour
cat app.log | jq 'select(.level == "error" and .timestamp > "2024-01-01T10:00:00")'

# Get average login duration
cat app.log | jq 'select(.event == "login_attempt") | .duration_ms' | awk '{sum+=$1; n++} END {print sum/n}'

# Find slowest requests
cat app.log | jq 'select(.event == "request_completed")' | jq -s 'sort_by(-.duration_ms) | .[0:10]'
```

---

## Ephemeral observability per task

For agent tasks that need isolated observability:

```bash
# scripts/start-obs-stack.sh
# Starts a per-worktree observability stack
WORKTREE_ID=${1:-default}
PORT_BASE=$((8100 + RANDOM % 900))

docker-compose -p "obs-$WORKTREE_ID" \
  -f docker-compose.obs.yml \
  up -d \
  --env LOG_PORT=$PORT_BASE \
  --env METRICS_PORT=$((PORT_BASE + 1))

echo "Log query: http://localhost:$PORT_BASE"
echo "Metrics: http://localhost:$((PORT_BASE + 1))"
echo "Stop with: docker-compose -p obs-$WORKTREE_ID down"
```

```yaml
# docker-compose.obs.yml
services:
  logs:
    image: victoriametrics/victoria-logs:latest
    ports:
      - "${LOG_PORT}:9428"
    
  metrics:
    image: victoriametrics/victoria-metrics:latest
    ports:
      - "${METRICS_PORT}:8428"
```

---

## Agent verification loop

This is the pattern agents should follow after making changes:

```markdown
## Agent verification checklist

After making a change:

1. Start the service
2. Check health endpoint: `curl http://localhost:8000/health`
3. Run the relevant scenario manually or via test
4. Query logs for errors: `cat app.log | jq 'select(.level == "error")'`
5. Check performance assertions: `python tests/performance/test_startup.py`
6. Compare behavior against definition of done in execution plan
7. If all pass → open PR
8. If any fail → diagnose from logs/metrics, fix, repeat from step 1
```

---

## UI observability (if applicable)

For projects with a frontend, agents need to see the UI:

```python
# Agent can use this to get DOM snapshot + screenshot
from playwright.sync_api import sync_playwright

def capture_ui_state(url: str) -> dict:
    with sync_playwright() as p:
        browser = p.chromium.launch()
        page = browser.new_page()
        page.goto(url)
        
        return {
            "screenshot": page.screenshot(path="snapshots/current.png"),
            "dom": page.content(),
            "console_errors": [],  # capture via page.on("console")
            "network_errors": []   # capture via page.on("requestfailed")
        }
```

---

## docs/observability.md skeleton

Generate this alongside AGENTS.md for the user's project:

```markdown
# Observability

## Log querying
Logs are written as structured JSON to stdout (and optionally to logs/).

Query locally:
```bash
# All errors
cat app.log | jq 'select(.level == "error")'

# Slow requests (> 500ms)
cat app.log | jq 'select(.event == "request_completed" and .duration_ms > 500)'
```

## Health check
```
GET http://localhost:[PORT]/health
→ {"status": "ok", "version": "...", "uptime_seconds": ...}
```

## Performance baselines
| Metric | Baseline | Gate |
|--------|----------|------|
| Startup time | < 800ms | CI test |
| API p95 latency | < 200ms | Load test |
| Memory at startup | < 256MB | CI test |

## Adding new metrics
All new timed operations should log `duration_ms` in the structured log event.
```
