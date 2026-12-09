# 04: /implement takes a ticket to tested code

**Spec:** docs/specs/build-phase.md
**Owner:** Agent
**Depends on:** 01 (Build-phase workflow in AGENTS.md)

## Outcome
`/implement <ticket ref>` turns one ready ticket into committed, tested code on the task branch, after one plan checkpoint. See D-6, D-11, D-12, D-13 and D-15.

## User stories
- US-2: As a developer, I want an agent to take one ticket to committed, tested code with one plan checkpoint, so that every ticket is built the same way.
- US-7: As an agent running any Build skill, I want one evidence log per task, so that evidence carries from `/implement` to the PR body.
- US-9: As a kpstack user in another repo, I want the Build skills to work without the companion skills installed, so that kpstack is portable.

## Acceptance criteria
- [ ] AC-10: Given the current branch is `main` or the session isn't in a linked worktree, it stops and points to `/isolate`.
- [ ] AC-11: Given a ticket whose dependency hasn't merged (D-12), it stops and names the blocking ticket, unless the user stacked the branch on that dependency's branch; then it says the PR must wait for the dependency.
- [ ] AC-12: It shows the plan (criteria restated, files to change, test seams) and waits for approval before changing any file.
- [ ] AC-13: For each acceptance criterion it records the failing run, then the passing run, in the evidence log, each with the commit SHA.
- [ ] AC-14: It hard-stops and reports when the same check fails twice in a row, the code contradicts the spec, or the work needs a new dependency or a public API or schema change.
- [ ] AC-15: It runs the repo's checks (D-15) and commits on the task branch. It exits only when every criterion has a passing test and the checks pass.
- [ ] AC-16: When `/tdd` or `/codebase-design` isn't installed, it follows its written-out fallback steps and says which skill was missing.

## Proof
- S2 scenario run: proves AC-10, AC-11, AC-14, AC-16.
- S3 dogfood run: proves AC-12, AC-13, AC-15.

## Context
Combines Matt Pocock's `implement` (ticket in, TDD at agreed seams, layered checks) with rstack's `code-structure` rules (existing architecture wins, one extraction at a time).
