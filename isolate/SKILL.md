---
name: isolate
description: Use before the first edit of any repository change to put the work in its own git worktree and branch from origin/main, or to confirm the worktree already assigned to this task.
---

Give each editing task its own worktree and branch, so the work never lands on `main` or mixes with another task. `/isolate` sets up git and stops: it writes no code. The worktree is **ready** when `git branch --show-current` inside it prints the task's branch.

## Input

- A task description, such as "add a cancel button to orders".
- Or a ticket reference: a ticket file path (`docs/tickets/<name>/NN-<slug>.md`) or a GitHub issue number. A ticket only supplies the name and the type; reading its criteria and dependencies is `/implement`'s job.

## Steps

Stop at the first step that fails, and report the command and its error. The one exception is `gh` (steps 3 and 8): when it fails, the report says what couldn't be checked and the steps carry on. Edit no file until step 6 passes.

1. **Check for existing isolation.** Work out the task's `<type>/<slug>` with step 4's type and slug rules, without the suffix check, then run `git rev-parse --path-format=absolute --git-dir --git-common-dir` and `git branch --show-current`. The session is in a **linked worktree** when the two paths differ. If it's in a linked worktree:
   - **Branch is exactly `<type>/<slug>`:** it's this task's worktree. Keep it.
   - **Branch is `<other type>/<slug>` or `<any type>/<slug>-N`, or the user may have meant this worktree for this task:** ask the user whether to reuse it. Keep it only if they say yes.
   - **Anything else:** it belongs to another task. Leave it as it is and work from the main checkout, the first path in `git worktree list`.

   If no worktree was kept so far, look in `git worktree list --porcelain` for a worktree on this task's branch, such as one an earlier run left behind. Keep one on exactly `<type>/<slug>`. Ask about one on `<other type>/<slug>` or `<any type>/<slug>-N`. Skip every other worktree. `cd` into the one you keep.

   A kept worktree still has to pass step 6's branch check (not `main`, not detached). Then skip to step 7 and report that you reused it.
2. **Sync.** `git fetch origin --prune`.
3. **Check for overlap.** Run `gh pr list --limit 200` and, for each open PR, `gh pr diff <n> --name-only`. Compare the files against the areas the task or ticket names. For each overlap, read that PR's diff for those files. Ask the user only when the changes conflict in behavior, the task depends on that PR's unfinished work, or ownership is unclear; otherwise list the overlap in the report and carry on. If `gh` fails, for example because it isn't installed or the remote isn't on GitHub, note in the report that the overlap check couldn't run.
4. **Name it.** Pick:
   - **type:** a conventional-commit type that fits the task: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`.
   - **slug:** kebab-case, two to four words. From a ticket file, drop the `NN-` prefix (`03-cancel-order.md` → `cancel-order`). From an issue, shorten its title.

   The branch is `<type>/<slug>` and the folder is `.worktrees/<slug>` at the main checkout's root. If `git show-ref --verify refs/heads/<type>/<slug>`, `git ls-remote --heads origin <type>/<slug>` or the folder finds an existing one, append a suffix (`-2`, `-3`, ...) to the slug and check again. A taken name always gets a new suffix; the existing branch and folder stay untouched.
5. **Create it.** From the main checkout's root: `git worktree add --no-track .worktrees/<slug> -b <type>/<slug> origin/main`. `--no-track` stops the new branch from tracking `main`; `/open-pr` later pushes it to its own remote branch with `-u`.
6. **Verify.** Inside the worktree, `git branch --show-current` must print `<type>/<slug>` (or the reused worktree's branch). If it prints `main`, nothing (detached HEAD) or another branch, stop. Then confirm `git check-ignore -q .worktrees/` succeeds in the main checkout; if it doesn't, add `.worktrees/` to `$(git rev-parse --git-common-dir)/info/exclude` (local only, never committed) and say so in the report. From here on, run every command from the worktree's absolute path.
7. **Install dependencies.** Only for a task that changes code in a repo with a lockfile: install with [references/dependencies.md](references/dependencies.md). Docs-only tasks and repos with no lockfile install nothing.
8. **Report stale worktrees.** Check every other worktree against [references/stale-worktrees.md](references/stale-worktrees.md) and list the ones that qualify. `/cleanup` removes them; `/isolate` only reports.
9. **Report.** Give the user:
   - worktree path and branch, and whether it was created or reused
   - base commit (`git rev-parse --short origin/main`)
   - overlapping PRs, or that the overlap check couldn't run
   - setup: dependencies installed, or what's missing (no `node_modules`, a `.env.example` with no `.env`, ...)
   - stale worktrees, with "run `/cleanup` to remove them"

If `/implement` ran `/isolate`, return to its next gate. Otherwise continue with the Build steps in the repo's `AGENTS.md`.

## Rules

- One worktree and one branch per task. Create new ones; leave other tasks' worktrees, branches and uncommitted work exactly as they are.
- Only tracked files arrive in a new worktree, and that's how it stays: `.env` and other untracked files remain where the user put them. When the task needs one, the report names the missing file for the user to create.

## Red flags

| Thought | Reality |
|---|---|
| "It's a tiny change, I'll do it on `main`" | Every edit gets a worktree. Step 6 is the gate. |
| "The name is taken in step 4, I'll reuse that branch" | Add a suffix. Step 1 already kept or skipped this task's worktree, so the existing branch belongs to some other work. |
| "I'll copy `.env` so tests run" | Name it in the report. The user creates it. |
| "That worktree is stale, I'll remove it" | List it. `/cleanup` checks it's safe to delete. |
