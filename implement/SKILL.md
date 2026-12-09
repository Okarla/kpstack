---
name: implement
description: Use when a ready ticket should become committed, tested code. Runs /isolate first if the session isn't in the ticket's worktree, checks the ticket's dependencies merged, waits for approval of a plan, then builds each acceptance criterion test-first and records the runs in the evidence log.
disable-model-invocation: true
---

Turn one ticket into committed, tested code on the task's branch. The work is **done** when every acceptance criterion in the ticket has a test that went red, then green, every run is in the evidence log, and the repo's checks pass on the final commit.

## Input

A ticket reference: a ticket file (`docs/tickets/<name>/NN-<slug>.md`) or a GitHub issue number. Read the whole ticket, and the spec it links. For an issue, read it with `gh issue view <n> --comments`. Say the ticket's title before you start.

If the user gives no ticket, ask for one, or suggest `/to-tickets`. If they'd rather build from a plan in the conversation, use it, and mark each criterion you write as yours so the user checks it.

## Entry gates

Stop at the first gate that fails, say which, and hand off nothing.

1. **Isolated.** Run `/isolate` with the ticket reference, every time. If the session is already in this ticket's worktree, `/isolate` keeps it; otherwise it creates one or asks the user which to use. If `/isolate` stops, stop too and give its report. Otherwise `cd` into the worktree path it reports, and run every later command there. Then confirm: `git rev-parse --path-format=absolute --git-dir --git-common-dir` prints two different paths, and `git branch --show-current` prints the worktree's branch, not `main` and not empty (a detached HEAD).
2. **Dependencies merged.** Every ticket under "Depends on" has merged, or this branch is stacked on its branch, using [references/dependencies.md](references/dependencies.md). Otherwise stop and name each blocking ticket.
3. **Checks known.** Use the repo's "Checks in this repo" section in `AGENTS.md`. If there isn't one, find the checks in the manifests (`package.json` scripts, `Makefile`, CI config) and confirm them with the user once.

## Steps

1. **Map the ticket onto the code.** Read the code each criterion touches, how similar behavior is built and tested, and the terms in `CONTEXT.md` and decisions in `docs/adr/` if the repo has them. The existing architecture wins. When a criterion needs a new module boundary or a shared operation, use `/codebase-design`.
2. **Plan.** Show the user:
   - each acceptance criterion, restated in a line
   - the seam that proves it, from the ticket's Proof section, and the existing test it follows
   - the files you expect to change
   - the order you'll build the criteria in

   Wait for approval, and create no file until the user approves.
3. **Open the evidence log.** Create `.artifacts/<slug>/evidence.md` in the worktree, where `<slug>` is the worktree's folder name, using the format in `AGENTS.md` ("Evidence log"), or append to it if it exists. Fill the header: task, ticket, branch, and base (`origin/main`, or the dependency's branch when stacked) with its commit. Write the approved plan under `Plan`.
4. **Build each criterion, in order.** Use `/tdd` for each one:
   1. **Red.** Write one test through the criterion's seam. Run it and watch it fail for the reason the criterion names. Record the command, the failing output and `git rev-parse --short HEAD` under `TDD runs`.
   2. **Green.** Write the least code that passes it. Record the passing run the same way.
   3. **Refactor** with the tests green.
   4. Run the type checker and the touched test files. Commit with the criterion in the message (`AC-3: ...`), add that commit's SHA next to the green run, then add the criterion to the `Criteria` table with status `untested: awaiting /prove` and a pointer to its runs. `/prove` sets the final status.

   A criterion with no automated seam, such as a docs change or an agent skill, still goes red then green: run the check or scenario the ticket names before the change (it fails) and after (it passes).
5. **Final checks.** Run the repo's full checks and test suite on the last commit. Record them under `Checks` with the SHA.
6. **Report.** List each criterion with its status, the commits, the checks run and their result, and anything you noticed outside the ticket's scope. Then hand off to `/prove`.

## Hard stops

Stop, record why in the log (or only in the report, if the log isn't open yet), and report the current state when:

- the same check fails twice in a row after you tried to fix it
- the code contradicts the ticket or the spec
- a criterion needs a new dependency, or a change to a public API or data schema the ticket doesn't describe
- the work grows past the ticket's criteria

The user decides how to continue. Leave the criterion's status as it is.

## Missing companion skills

`/tdd` and `/codebase-design` are companion skills that kpstack doesn't ship. If one isn't installed, say which, and follow [references/fallbacks.md](references/fallbacks.md) for that step.

## Red flags

| Thought | Reality |
|---|---|
| "The plan is obvious, I'll start coding" | The plan needs the user's approval first. |
| "I'll write the code, then the test" | The test goes red first. A test that never failed proves nothing. |
| "The red run doesn't need recording" | `/prove` and the PR body cite it. Record it. |
| "This failure is flaky, I'll rerun until green" | A second failure is a hard stop. |
| "While I'm here, I'll fix this too" | Note it in the report. Build only the ticket. |
| "I'm already on a branch, I can skip `/isolate`" | Run it. It checks the branch belongs to this ticket and keeps it if so. |
| "The dependency is nearly merged" | Merged, or stacked by the user. Otherwise name it as blocking. |
