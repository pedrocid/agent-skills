# Quality gate selection

Select evidence by risk and ecosystem maturity. Prefer one canonical command that composes the
applicable gates.

| Concern | Required evidence | Selection guidance |
| --- | --- | --- |
| Formatting | Deterministic formatter check | Use the ecosystem-standard formatter in check mode. |
| Static correctness | Strict compiler and linter | Enable warnings-as-errors and the strictest practical mode. |
| Unit behavior | Fast tests through stable interfaces | Focus on complex pure logic and boundary conditions. |
| Integration | Real component collaboration | Use disposable local dependencies or hermetic test instances. |
| Acceptance | Executable user-visible behavior | Use Gherkin when shared product language adds value. |
| End-to-end | Real critical path | Use the actual process, transport, UI, device, or deployment target. |
| Coverage | All production paths measured | Start at 100% for new code; never count unrelated or generated code. |
| Test sensitivity | Mutation or equivalent fault injection | Require 90% or higher and inspect every survivor. |
| Architecture | Dependency and boundary rules | Reject cycles, forbidden layer access, and test-to-production leakage. |
| Supply chain | Locked dependencies and vulnerability scan | Fail on moderate-or-higher known vulnerabilities by default. |
| Secrets | Repository and artifact scan | Scan staged changes and CI inputs without printing secret values. |
| Dead code | Unused symbol, file, and dependency scan | Keep exceptions explicit and narrowly scoped. |
| Compatibility | Supported toolchain matrix | Test only promised versions, but test every promised critical target. |
| Performance | Measured budgets and regression comparison | Derive budgets from product needs and target hardware. |
| Accessibility | Automated checks plus manual assistive verification | Cover relevant platform accessibility APIs and input modes. |
| Reliability | Retry-free deterministic runs and failure injection | Detect flakiness; do not hide it with retries. |
| Documentation | Executable examples and validated human docs | Keep commands synchronized with automation. |

## Tool selection rules

1. Discover existing project-native tools before adding dependencies.
2. Prefer official, maintained, and widely adopted tools compatible with the pinned toolchain.
3. Verify compatibility from installed metadata or primary documentation.
4. Install the minimum set that covers distinct risks; avoid duplicate tools with identical signal.
5. Run each tool against a controlled failure when practical to prove that it can block a change.
6. Generate machine-readable reports for CI and readable reports for humans when the tool supports
   both.

## Empty-project semantics

Allow a gate to report not applicable only while its target truly does not exist. Encode the
transition so that adding production source automatically activates coverage, mutation, dead-code,
and test-discovery requirements. Never use a permanent `pass with no tests` escape hatch after
production code appears.
