---
name: software-project-quality-foundation
description: Establish a constraint-first, test-first quality foundation before production code for any software project across languages, platforms, build systems, and repository hosts. Use when starting, scaffolding, or bootstrapping a project or repository; setting up TDD, BDD, Gherkin, unit, integration, end-to-end, coverage, mutation, static-analysis, QA, hooks, or CI gates; or surrounding coding agents with enforceable constraints before implementation.
---

# Software Project Quality Foundation

Build the quality system before the feature system. Adapt every gate to the repository's actual
language, platform, risks, and available tooling. Do not impose a familiar stack on an unrelated
project.

## Workflow

1. Inspect the environment.
   - Read repository instructions and existing configuration.
   - Identify languages, platforms, build systems, package managers, deployment targets, and CI.
   - Preserve unrelated user changes.
   - Verify tool versions and prefer maintained first-party ecosystem tools.

2. Define the quality contract.
   - Confirm the intended public interface and the first high-value behavior.
   - Rank risks: correctness, safety, security, compatibility, performance, accessibility,
     determinism, data quality, and operability.
   - Select gates from [gate-selection.md](references/gate-selection.md).
   - Add platform-specific evidence from [platform-adaptation.md](references/platform-adaptation.md).
   - Record every command, threshold, artifact, and non-applicable gate in an agent-readable project
     contract and concise human documentation.

3. Create the empty foundation.
   - Initialize version control without overwriting existing work.
   - Pin the runtime, compiler, package manager, and dependency resolution where the ecosystem
     supports it.
   - Configure formatting, linting, warnings-as-errors, strict compilation, dependency auditing,
     secret detection, architecture rules, dead-code checks, and documentation validation as
     applicable.
   - Configure unit, integration, contract, acceptance, and end-to-end test boundaries according to
     risk. Prefer Gherkin for user-observable workflows; prefer executable contract tests when
     Gherkin would add ceremony without clarity.
   - Configure coverage across the tests that exercise production behavior. Do not measure an empty
     or irrelevant suite.
   - Configure mutation testing when the ecosystem has a maintained mutator. Otherwise select the
     strongest available alternative: property-based, fuzz, differential, metamorphic, or fault-
     injection testing. Document the substitution.
   - Add local hooks for fast checks and CI for the complete gate.
   - Make report artifacts discoverable and keep generated output out of version control.

4. Prove the foundation.
   - Run every tool instead of assuming configuration validity.
   - Make the empty-project gate green without fabricating tests or metrics.
   - Treat zero discovered tests, skipped suites, unsupported versions, ignored build scripts,
     missing plugins, and unmeasured production files as failures once production code exists.
   - Verify that CI runs the same canonical commands as local development.

5. Implement one tracer bullet.
   - Write one externally observable test through a public interface.
   - Run it and retain evidence that it fails for the expected missing behavior.
   - Add only the dependency and production code required by that failure.
   - Run the focused test, coverage, mutation or its substitute, and the complete quality gate.
   - Strengthen the same test when mutation or fault injection exposes an assertion gap.
   - Refactor only while every gate is green.

6. Hand off evidence.
   - Report the public behavior, exact gates, thresholds, commands, results, and generated reports.
   - Identify deliberately unsupported behavior as the next possible tracer bullets.
   - Never describe an unexecuted gate as configured successfully.

## Non-negotiable constraints

- Test behavior through public interfaces; avoid coupling tests to private structure.
- Replace nondeterministic external boundaries only inside tests; never mock internal collaborators
  by default.
- Never weaken thresholds, disable rules, suppress warnings, skip tests, or regenerate snapshots
  merely to make a gate pass.
- Keep one red-green vertical slice in flight. Do not write a horizontal backlog of speculative
  tests before implementation.
- Require a reproducing test before every defect fix.
- Keep the canonical full-quality command deterministic, non-interactive, and suitable for CI.
- Require real platform verification when the product depends on a browser, device, simulator,
  hardware target, database, network service, model, or deployment environment.
- Stop and explain when a critical gate has no credible tool or evidence path; do not silently omit
  it.

## Default thresholds

Start strict while the project is small:

- Require 100% statement, branch, function, and line coverage for new production code unless the
  ecosystem exposes a more meaningful coverage model.
- Require at least a 90% mutation score and review every survivor.
- Fail on formatter drift, compiler warnings, linter warnings, architecture violations, dead code,
  undefined acceptance steps, skipped required tests, and moderate-or-higher known dependency
  vulnerabilities.
- Use risk-based performance, accessibility, reliability, and resource budgets rather than generic
  numbers.

Change a default only for a documented technical reason agreed with the user, never because the
implementation failed the gate.
