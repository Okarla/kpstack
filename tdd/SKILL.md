---
name: tdd
description: Use when building a feature or fixing a bug test-first, usually called by /implement for each acceptance criterion. Runs red, green, refactor one criterion at a time through the seam the plan names, and records each run in the evidence log. Also use when the user mentions "red-green-refactor" or wants integration tests.
---

# Test-Driven Development

Each cycle takes one acceptance criterion from a failing test to clean, passing code. A cycle is **done** when:

- its test went red for the reason the criterion names, then green
- the refactor left it green
- both runs and the refactor note are in the evidence log with their commit SHA

Before the first cycle, read `CONTEXT.md`, if the repo has one, so test names match the project's domain language, and respect the decisions in `docs/adr/` for the area you're touching.

## What a good test is

Tests verify behavior through public interfaces, not implementation details. Code can change entirely; tests shouldn't. A good test reads like a specification: "user can checkout with valid cart" tells you exactly what capability exists, and it survives refactors because it doesn't care about internal structure.

See [tests.md](tests.md) for examples and [mocking.md](mocking.md) for when to mock.

## Seams: where tests go

A **seam** is the public boundary you test at: the interface where you observe behavior without reaching inside. Tests live at seams, never against internals.

**Test only at agreed seams.** Each criterion's seam comes from the ticket's Proof section and the plan the user approved in `/implement`. No test is written at a seam the plan doesn't name. If a criterion turns out to need a different seam, stop and ask before writing the test.

When `/tdd` runs on its own, with no ticket or plan, agree the seams with the user before the first test, and keep the log at `.artifacts/<slug>/evidence.md` in the `AGENTS.md` format, where `<slug>` is the worktree's folder name. Create it if it's missing.

When the shape of the interface is itself in question, such as how deep the module is or where the seam belongs, use `/codebase-design`.

## The cycle

Run one cycle per criterion, in the plan's order.

1. **Red.** Write one test through the criterion's seam. Run it. It must fail, and the failure must be the missing behavior, not a typo, an import error or a broken fixture. Fix the test until it fails for the right reason. Record the command, the failing output and `git rev-parse --short HEAD` under `TDD runs` in `.artifacts/<slug>/evidence.md`.
2. **Green.** Write the least code that makes it pass. Don't anticipate later criteria or add speculative features. Run it again and record the passing run the same way.
3. **Refactor.** With the tests green, run the clean-code pass in `/implement`'s [references/clean-code.md](../implement/references/clean-code.md) over this criterion's diff. If `/implement` isn't installed next to this skill, clean up the diff yourself: cut comments that restate the code, dead code and duplicated logic, and move any special case bolted onto a shared path into the code that owns it. Behavior stays the same. Run the tests after each change, and note under the green run what the pass changed, or that it changed nothing.
4. **Check and commit.** Run the type checker and the touched test files. Commit with the criterion in the message, such as `AC-3: ...`, and add the commit's SHA next to the green run.

When `/tdd` runs on its own, run the checks under "Checks in this repo" in `AGENTS.md` on the final commit after the last criterion. Under `/implement`, its final checks step runs them instead.

A criterion with no automated seam, such as a docs change or an agent skill, still goes red then green. Run the check or scenario the ticket names before the change, where it fails, and after, where it passes.

## Anti-patterns

- **Implementation-coupled**: mocks internal collaborators, tests private methods, or verifies through a side channel (querying the database instead of using the interface). The tell: the test breaks when you refactor but behavior hasn't changed.
- **Tautological**: the assertion recomputes the expected value the way the code does (`expect(add(a, b)).toBe(a + b)`, a snapshot derived by hand the same way, a constant asserted equal to itself), so it passes by construction and can never disagree with the code. Expected values must come from an independent source of truth: a known-good literal, a worked example, the spec.
- **Horizontal slicing**: writing all tests first, then all implementation. Bulk tests verify _imagined_ behavior: you test the _shape_ of things rather than user-facing behavior, the tests go insensitive to real changes, and you commit to test structure before understanding the implementation. Work in **vertical slices** instead: one test, one implementation, repeat, each test a **tracer bullet** that responds to what the last cycle taught you.

## Red flags

| Thought | Reality |
|---|---|
| "I'll write the tests for all the criteria first" | One criterion per cycle. Bulk tests check imagined behavior. |
| "It failed, that's red" | Red means it failed for the reason the criterion names. An import error isn't red. |
| "The red run doesn't need recording" | `/prove` and the PR body cite it. Record it with its SHA. |
| "It's green, so I'll commit" | Run the refactor step first, then the checks. |
| "This internal function is easier to test" | Test at the seam the plan names. Ask before testing anywhere else. |
