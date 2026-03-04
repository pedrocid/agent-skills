---
name: github-issue-flow
description: 'End-to-end GitHub issue implementation workflow. Use when asked to work or implement a GitHub issue locally: fetch details via gh, analyze and plan, create a feature branch, implement with project conventions, test, commit, push, open a PR referencing the issue ("Closes #NUM"), and trigger a code review sub-agent. Prereqs: git and GitHub CLI configured; run from the target repository root.'
---

# GitHub Issue Implementation Flow

Use this skill to implement a GitHub issue from start to finish using the GitHub CLI (`gh`) and standard Git workflows. The flow mirrors the expected process in issue.md and emphasizes high-quality, incremental work.

## Quick Start

From the repository root:

```bash
# 1) Inspect the issue
ISSUE_NUMBER=123
gh issue view "$ISSUE_NUMBER"

# 2) Create a feature branch
SHORT_SLUG="short-description"
git checkout main
git pull origin main
git checkout -b "feature/issue-$ISSUE_NUMBER-$SHORT_SLUG"

# 3) Implement, build, and test iteratively
#    (Follow repo conventions and CLAUDE.md if present)

# 4) Commit with clear messages
git add -A
git commit -m "Implement <scope>: <concise summary>"

# 5) Push and open a PR referencing the issue
git push -u origin "feature/issue-$ISSUE_NUMBER-$SHORT_SLUG"
# Use a PR body or title that includes:  Closes #$ISSUE_NUMBER
# Example with gh:
# gh pr create --fill --title "<title> (Closes #$ISSUE_NUMBER)" --body "<summary>\n\nTest Plan: <steps>\n\nCloses #$ISSUE_NUMBER"
```

## Step-by-step Workflow

### 1. Fetch Issue Details
- Use `gh issue view <ISSUE_NUMBER>` to gather:
  - Title
  - Description/body
  - Labels
  - Acceptance criteria (if present)

### 2. Analyze and Plan
- Understand the requested change and intended behavior.
- Identify files to add/modify and impacted modules.
- Consider project architecture and conventions; consult `CLAUDE.md` if present in the repo.

### 3. Create Feature Branch
Create a descriptive branch from `main`:

```bash
git checkout main && git pull origin main
git checkout -b "feature/issue-<ISSUE_NUMBER>-<short-description>"
```

### 4. Implement the Solution
- Write clean, well-structured code following project patterns.
- Add localization strings if needed (English + Spanish).
- Build locally and ensure no compilation errors.

### 5. Test the Implementation
- Build the project to confirm a clean compile.
- Run existing tests where applicable.
- Perform targeted manual verification of the change.

### 6. Commit Changes
- Make small, meaningful commits with clear messages describing what changed and why.
- Keep messages in English.

### 7. Push and Create PR
- Push the feature branch to origin.
- Open a PR that:
  - References the issue using: `Closes #<ISSUE_NUMBER>`
  - Summarizes the changes and rationale
  - Includes a concrete test plan (steps, expected outcomes)

### 8. Review the PR (Sub-agent)
- Launch a code review sub-agent/task to review the PR diff.
- Ask for feedback on:
  - Code quality and best practices
  - Potential bugs or edge cases
  - Suggestions for improvement
  - Compliance with project conventions
- Address review findings before considering the task done.

## Important Notes
- Follow all guidelines in `CLAUDE.md` when present in the repository.
- All code and commit messages must be in English.
- User-facing strings must be localized in English and Spanish when applicable.
- Compile and test after each significant change.
