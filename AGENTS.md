# Agent workflow

kpstack takes work from an idea to a reviewed pull request. Pick the parts of
this workflow that fit the task. It governs this repo and can be copied into
other repos; replace "Checks in this repo" with that repo's checks.

- Read-only work (questions, reviews, investigations) needs no branch, commit,
  or PR. If it turns into edits, isolate them first.
- Small documentation edits: isolate, run content and link checks, open a PR.
  No runtime evidence or review loop.
- Code changes: isolate, implement, prove, review, open a PR.
- New features that aren't specified yet start with planning.
- A request for a plan, review, or local experiment does not imply a PR.

Each step names the skill that does it. If a skill isn't installed, follow the
step's description directly and say which skill was missing.

## Plan

1. **Grill.** `/ideate` when the idea is fuzzy or the user wants it
   stress-tested. Optional.
2. **Spec.** `/to-spec` turns the agreed idea into a spec.
3. **Tickets.** `/to-tickets` splits the spec into independently grabbable
   vertical slices. Each ticket then runs through Build below on its own.

## Build

A Build skill that stops reports the real state and hands off nothing.

4. **Isolate.** `/isolate` before any repository edit: a new worktree at
   `.worktrees/<slug>` (gitignored) on `<type>/<slug>` from `origin/main`,
   after checking open PRs for overlap. It keeps a worktree already assigned
   to this task. `/implement` runs it first, so a ticket needs no separate
   `/isolate`. Never build on `main`.
5. **Implement.** `/implement <ticket>` takes one ticket to committed, tested
   code: it checks the ticket's dependencies have merged, waits for approval
   of its plan, then builds each acceptance criterion test-first with `/tdd`
   (`/codebase-design` for new boundaries). The project's existing
   architecture wins.
6. **Prove.** `/prove` for changed runtime behavior: a bug fix is reproduced
   on `origin/main` and shown fixed on the branch; a feature cites its red
   test and shows the runtime result.
7. **Review.** `/review-loop` for code and executable workflow changes. It
   runs `/code-review`, fixes Required findings, and re-runs until the
   review is clean or it hits its cap of 5 rounds; `--second-opinion` adds
   a final Codex pass. Report the real outcome; never claim a clean review
   you didn't get, and never raise the cap on your own.
8. **Open the PR.** `/open-pr` when the task calls for a PR: it checks the
   Done list, rebases onto `origin/main`, re-runs checks, pushes, opens the
   PR with a body built from the evidence log, and presents the PR URL.
9. **Clean up.** `/cleanup` after PRs merge: it removes worktrees whose work
   is merged and safe to drop, and reports the rest.

### Evidence log

Each task keeps one log at `.artifacts/<slug>/evidence.md` in its worktree
(gitignored). Every Build skill appends to it; `/open-pr` turns it into the
PR body, which is the permanent record. It starts with a header (task,
ticket if any, branch, base branch and its commit; the base is `main`, or
the dependency's branch when the user stacked this one on it) and has these sections:

- `Plan`: the approved plan from `/implement`.
- `Criteria`: a table of acceptance criterion, status (`passed`, `failed`,
  `untested: <reason>`) and a pointer to its evidence.
- `TDD runs`: each criterion's failing run, then its passing run.
- `Runtime evidence`: `/prove`'s before and after captures.
- `Review rounds`: each round's findings and what happened to each.
- `Checks`: each run of the repo's checks.

Stamp every entry with the commit SHA it ran against. Put long output in a
sibling file and link to it. Never record secrets, tokens or `.env` values.

### Checks

Skills run the commands under [Checks in this repo](#checks-in-this-repo). If that section
is missing, find the checks in the repo's manifests (`package.json`
scripts, `Makefile`, CI config), confirm them with the user once, and report
which ones ran.

### Done

A task that opens a PR is done when all of these hold:

- The changes are limited to the task, on its own branch, not `main`.
- The checks pass, and pass again after rebasing onto the base branch.
- Runtime changes have before and after evidence; docs changes have their
  content and link check results.
- "Writing for humans" ran over the commit messages, PR title and PR body.
- The PR body says what changed, how it was tested and the risks.
- The PR is not merged unless the user asked.

A task with a ticket also needs:

- Every acceptance criterion `passed`, or `untested` with a reason, in the
  evidence log, and the evidence in the PR body.
- A `Ticket:` line in the PR body with the ticket path. For a GitHub issue
  ticket, write `Closes #<n>` instead. Dependent tickets count a file ticket
  as merged when a merged PR has its `Ticket:` line, and an issue ticket
  when the issue is closed by a merged PR.

A code or executable workflow change also needs its review outcome in the
PR body: clean, or the real state at the cap.

## Writing for humans

Run `/unslop` over text a person will read before you commit, post, or send
it: commit messages, PR titles and bodies, docs, code comments. Apply it only
to text you wrote or changed.

## Multi-agent rules

- Never commit to `main`.
- One worktree and one branch per task and per agent. Never touch another
  agent's worktree, branch, or uncommitted work.
- Before starting, skim open PRs (`gh pr list`, `gh pr diff <n> --name-only`)
  for overlap. Ask only when changes conflict in behavior, depend on
  unfinished work, or ownership is unclear.
- Never plain `--force`. Use `--force-with-lease`, only on your own branch.
- Regenerate lockfiles on conflict; never hand-merge them.
- Worktrees share ports and databases. Confirm a dev server is *yours* before
  trusting it, and don't run schema experiments against a shared database.
- If a conflict can't be resolved confidently, stop and report.

## Checks in this repo

- `git diff --check` for whitespace.
- `npx skills add ./ --list` must list every skill folder at the repo root.
- Each `<name>/SKILL.md` has `name` (matching the folder) and a
  `description` that says when to use it.
- Check that local links and file references in changed docs resolve.
