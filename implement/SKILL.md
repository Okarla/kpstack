---
name: implement
description: Use when a ready ticket should become committed, tested code. With no ticket given, it picks the next ready one and asks before starting. Runs /isolate first to set up or confirm the ticket's worktree, checks the ticket's dependencies merged, waits for approval of a plan, then builds each acceptance criterion test-first and records the runs in the evidence log.
disable-model-invocation: true
---

Turn one ticket into committed, tested code on the task's branch. The work is **done** when every acceptance criterion in the ticket has a test that went red, then green, every run is in the evidence log, and the repo's checks pass on the final commit.

## Input

A ticket reference: a ticket file (`docs/tickets/<name>/NN-<slug>.md`) or a GitHub issue number. Read the whole ticket, and the spec it links. For an issue, read it with `gh issue view <n> --comments`. Say the ticket's title before you start.

If the user gives no ticket and no description of the change, pick the next ready ticket with [references/next-ticket.md](references/next-ticket.md), and wait for the user to confirm it. For a small change, such as a bug fix, build from the user's description and a plan in the conversation, and mark each criterion you write as yours so the user checks it.

## Entry gates

Stop at the first gate that fails, say which, and hand off nothing.

1. **Isolated.** Run `/isolate` every time, with the ticket reference, or with the task description when there's no ticket. If `/isolate` stops, stop and give its report. Otherwise `cd` into the worktree path it reports and run every later command there.

   If a later gate fails, name that worktree in the report, so the user can keep it or remove it with `/cleanup`.
2. **Dependencies merged.** Every ticket under "Depends on" has merged, or this branch is stacked on its branch, using [references/dependencies.md](references/dependencies.md). Otherwise stop and name each blocking ticket.
3. **Checks known.** Use the repo's "Checks in this repo" section in `AGENTS.md`. If there isn't one, find the checks in the manifests (`package.json` scripts, `Makefile`, CI config) and confirm them with the user once.

## Steps

1. **Map the ticket onto the code.** Read the code each criterion touches, how similar behavior is built and tested, and the terms in `CONTEXT.md` and decisions in `docs/adr/` if the repo has them. The existing architecture wins. When a criterion needs a new module boundary or a shared operation, use `/codebase-design`.
2. **Plan.** Before you plan, look for the simplest approach: one that extends an existing abstraction so fewer branches, flags and helpers are needed, over one that adds special cases. Stay inside the code the ticket touches; a restructure outside it goes in the report as a follow-up. Show the user:
   - the approach, and in a line why it's the simplest that fits
   - the module and seam `/codebase-design` chose, and why, if it ran
   - each acceptance criterion, restated in a line
   - the seam that proves it, from the ticket's Proof section, and the existing test it follows
   - the files you expect to change
   - the order you'll build the criteria in

   Wait for approval, and create no file until the user approves.
3. **Open the evidence log.** Create `.artifacts/<slug>/evidence.md` in the worktree, where `<slug>` is the worktree's folder name, using the format in `AGENTS.md` ("Evidence log"), or append to it if it exists. Fill the header: task, ticket, branch, and base, a bare branch name (`main`, or the dependency's branch when stacked), with its commit. That commit, the **base SHA**, is where this branch starts: run `git fetch origin <base branch>`. If the branch has no commits of its own yet (`git rev-list --count origin/<base branch>..HEAD` prints 0), run `git merge --ff-only origin/<base branch>` first, so it starts from the latest base. Then take `git merge-base HEAD origin/<base branch>`. Take it again on every run and update the header: once the branch has commits, the base SHA stays the same when the base branch moves on, and changes only if this branch is rebased or a stacked dependency's branch is rewritten. Write the approved plan under `Plan`.

   Then record a baseline: on the base SHA, run the same commands step 5 runs, the repo's checks and the full test suite, and record the result under `Checks` as the baseline, with the base SHA. Name each failure: the test, the lint error, the file. A check that only looks at changed files, such as a link check on changed docs, passes at baseline. Run them where HEAD is the base:
   - in the worktree, if it has no commits past the base and no uncommitted changes other than the gitignored evidence log
   - otherwise in a temporary checkout: `d=$(mktemp -d); echo "$d"; git worktree add --detach "$d" <base SHA>`, and keep the printed path. Run the checks there, but write the results to this worktree's evidence log. When the baseline is recorded, run `git worktree remove --force <that path>`, then `git worktree prune`.

   Install dependencies from the lockfile wherever the baseline runs, if the checks need them, so a missing install doesn't read as a failure.

   If the log already has a passing baseline for the same base SHA, keep it. Otherwise run it again: a red result may have come from the environment, or the base may have been fixed since.

   If anything fails on the base, stop before building: that's a hard stop. Name each failure, so the user can fix the base first. A red baseline can't be waived from inside `/implement`: the later skills need the checks to pass, so a ticket built on a red base won't get past `/review-loop`. Once the fix is on the base branch, running `/implement` again fast-forwards the still-empty branch onto it and takes a new baseline.
4. **Build each criterion, in order.** Use `/tdd` for each one:
   1. **Red.** Write one test through the criterion's seam. Run it and watch it fail for the reason the criterion names. Record the command, the failing output and `git rev-parse --short HEAD` under `TDD runs`.
   2. **Green.** Write the least code that passes it. Record the passing run the same way.
   3. **Refactor** with the tests green. Run the clean-code pass in [references/clean-code.md](references/clean-code.md) over this criterion's diff. Behavior stays the same.
   4. Run the type checker and the touched test files. Commit with the criterion in the message (`AC-3: ...`), add that commit's SHA next to the green run, then add the criterion to the `Criteria` table with status `untested: awaiting /prove` and a pointer to its runs. `/prove` sets the final status.

   A criterion with no automated seam, such as a docs change or an agent skill, still goes red then green: run the check or scenario the ticket names before the change (it fails) and after (it passes).
5. **Final checks.** Run the repo's full checks and test suite on the last commit. Record them under `Checks` with the SHA. The baseline passed, so any failure here is this ticket's to fix.
6. **Report.** List each criterion with its status, the commits, the checks run and their result, and anything you noticed outside the ticket's scope. Then hand off to `/prove`.

## Hard stops

Stop, record why in the log (or only in the report, if the log isn't open yet), and report the current state when:

- the repo's checks or test suite fail on the base commit, before any change
- the same check fails twice in a row after you tried to fix it
- the code contradicts the ticket or the spec
- a criterion needs a new dependency, or a change to a public API or data schema the ticket doesn't describe
- the work grows past the ticket's criteria
- the clean-code pass needs a change to a file the approved plan doesn't name, new or existing
- a change takes a file you write by hand from under 1,000 lines to over it (generated files and lockfiles don't count)

The user decides how to continue, except at a red baseline, which only a fix to the base clears. Leave the criterion's status as it is.

## Red flags

| Thought | Reality |
|---|---|
| "The plan is obvious, I'll start coding" | The plan needs the user's approval first. |
| "I'll write the code, then the test" | The test goes red first. A test that never failed proves nothing. |
| "The red run doesn't need recording" | `/prove` and the PR body cite it. Record it. |
| "This failure is flaky, I'll rerun until green" | A second failure is a hard stop. |
| "While I'm here, I'll fix this too" | Note it in the report. Build only the ticket. |
| "It works, so it's done" | Working is green. Run the clean-code pass before you commit. |
| "One more `if` here is the quickest fix" | A special case in a shared path is a design problem. Move it into the abstraction that owns the concept. If that's in a file the plan doesn't name, stop and ask. |
| "This restructure would make everything cleaner" | Simplify the code the ticket touches. Report the wider restructure as a follow-up. |
| "That check was already failing, I'll build anyway" | A red baseline is a hard stop. Name the failing checks. |
| "I'm already on a branch, I can skip `/isolate`" | Run it. It checks the branch belongs to this ticket and keeps it if so. |
| "The dependency is nearly merged" | Merged, or stacked by the user. Otherwise name it as blocking. |
