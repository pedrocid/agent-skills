# Platform adaptation

Use these additions after applying the common gate catalog. Combine sections for multi-platform
systems.

## Web frontends

- Verify semantics, keyboard navigation, responsive layouts, accessibility, and supported browsers.
- Exercise critical journeys in a real browser and inspect console, network, and runtime errors.
- Add bundle-size and rendering-performance budgets where user experience depends on them.

## Backends and distributed systems

- Test the real transport, serialization, authentication boundary, timeouts, cancellation, and
  partial failures.
- Use contract tests for external providers and deterministic local substitutes in automated suites.
- Verify migrations, observability, idempotency, concurrency, and deployed health where applicable.

## Mobile, desktop, and television apps

- Build and run on the supported simulator or device, not only the host compiler.
- Verify lifecycle, persistence, offline behavior, accessibility services, permissions, signing, and
  platform integrations.
- Add UI automation only for critical journeys; keep domain behavior below the UI independently
  testable.

## Games and interactive media

- Test deterministic state transitions, input mappings, collision or navigation rules, save and
  restore, content dependencies, performance budgets, and export artifacts.
- Perform real playtests for feel, readability, pacing, and soft-lock risks that automated tests
  cannot establish.

## Libraries, SDKs, and command-line tools

- Treat the public API, binary interface, exit codes, streams, and generated artifacts as contracts.
- Test supported runtime or compiler versions and compatibility with representative consumers.
- Verify packaging from a clean external project rather than only inside the source repository.

## Embedded and hardware-dependent systems

- Separate host-testable logic from hardware boundaries.
- Add static analysis, cross-compilation, resource budgets, protocol tests, and hardware-in-the-loop
  evidence where safety or timing depends on the target.
- Verify failure modes for power loss, clock drift, unavailable peripherals, and corrupted input.

## Data, machine learning, and scientific software

- Validate schemas, lineage, leakage, reproducibility, seeds, numerical tolerances, and dataset
  slices.
- Add property, metamorphic, and differential tests when exact expected outputs are inappropriate.
- Track model or algorithm quality, latency, memory, fairness, and drift with explicit acceptance
  bounds.

## Infrastructure and deployment code

- Validate syntax and policy, then test plans in an isolated environment before applying changes.
- Scan images, manifests, permissions, secrets, and dependency provenance.
- Verify rollback, disaster recovery, drift detection, and post-deployment health.

## Security- or safety-critical software

- Add threat modeling, abuse cases, security scanning, provenance, review separation, and auditable
  evidence.
- Use language-appropriate fuzzing, sanitizers, formal methods, or static analyzers.
- Treat minimum regulatory requirements as a floor, not the complete quality strategy.
