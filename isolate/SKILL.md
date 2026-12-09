---
name: isolate
description: Use before the first edit of any repository change (feature, fix, docs, ticket) to put the work in its own git worktree and branch from origin/main, or to confirm the worktree already assigned to this task. Read-only work (questions, reviews, investigations) skips it.
---

Give each editing task its own worktree and branch, so the work never lands on `main` or mixes with another task. `/isolate` sets up git and stops: it writes no code. The worktree is **ready** when `git branch --show-current` inside it prints the task's branch.

## Input

- A task description, such as "add a cancel button to orders".
- Or a ticket reference: a ticket file path (`docs/tickets/<name>/NN-<slug>.md`) or a GitHub issue number. A ticket only supplies the name and the type; reading its criteria and dependencies is `/implement`'s job.
- Optionally a base other than `origin/main`, when the user names one.

## Steps

Stop at the first command that fails, and report the command and its error. The one exception is `gh` in step 3, which only limits the report. Edit no file until step 6 passes.

1. **Check for existing isolation.** Run `git rev-parse --git-dir --git-common-dir` and `git branch --show-current`. The session is in a **linked worktree** when the two paths differ. If it is in a linked worktree on a non-`main` branch that belongs to this task (the branch matches the task or ticket, or the user says so), keep it: skip to step 7 and report that you reused it. A linked worktree for a different task is someone else's: leave it as it is and work from the main checkout, the first path in `git worktree list`.
2. **Sync.** `git fetch origin --prune`.
3. **Check for overlap.** Run `gh pr list` and, for each open PR, `gh pr diff <n> --name-only`. Compare the files against the areas the task or ticket names. For each overlap, read that PR's diff for those files. Ask the user only when the changes conflict in behavior, the task depends on that PR's unfinished work, or ownership is unclear; otherwise list the overlap in the report and carry on. If `gh` isn't installed or the remote isn't on GitHub, say so in the report and carry on.
4. **Name it.** Pick:
   - **type:** a conventional-commit type that fits the task: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`.
   - **slug:** kebab-case, two to four words. From a ticket file, drop the `NN-` prefix (`03-cancel-order.md` → `cancel-order`). From an issue, shorten its title.

   The branch is `<type>/<slug>` and the folder is `.worktrees/<slug>` at the main checkout's root. If `git show-ref --verify refs/heads/<type>/<slug>`, `git ls-remote --heads origin <type>/<slug>` or the folder finds an existing one, append a short suffix (`-2`, `-3`, ...) to the slug and check again. A name that exists always gets a new suffix; the existing branch and folder stay untouched.
5. **Create it.** From the main checkout's root:
   1. Confirm `git check-ignore -q .worktrees/` succeeds. If it doesn't, add `.worktrees/` to `.git/info/exclude` (local only, never committed) and say so in the report.
   2. `git worktree add --no-track .worktrees/<slug> -b <type>/<slug> origin/main`. `--no-track` keeps the new branch from tracking `main`, so a later push goes to its own branch.

   Only tracked files arrive in the new worktree. Leave `.env` files and other untracked files where they are; step 8 reports any the task may need.
6. **Verify.** Inside the worktree, `git branch --show-current` must print `<type>/<slug>`. If it prints `main` or anything else, stop. From here on, run every command from the worktree's absolute path.
7. **Install dependencies.** Only for a task that changes code in a repo with a lockfile: install with [references/dependencies.md](references/dependencies.md). Docs-only tasks and repos with no lockfile install nothing.
8. **Report stale worktrees.** Check every other worktree against [references/stale-worktrees.md](references/stale-worktrees.md) and list the ones that qualify. Removing them is `/cleanup`'s job; `/isolate` only reports.
9. **Report.** Give the user:
   - worktree path and branch, and whether it was created or reused
   - base commit (`git rev-parse --short origin/main`)
   - overlapping PRs, or that the overlap check couldn't run
   - setup: dependencies installed, or what's missing (no `node_modules`, a `.env.example` with no `.env`, ...)
   - stale worktrees, with "run `/cleanup` to remove them"

Then continue with the Build steps in the repo's `AGENTS.md`.

## Rules

- One worktree and one branch per task. Create new ones; leave other tasks' worktrees, branches and uncommitted work exactly as they are.
- Copy no untracked file into the worktree. When the task needs a `.env`, tell the user which file is missing and let them create it.
- Worktrees share ports and databases. Before trusting a running dev server, confirm with `lsof -i :<port>` that its process runs from this worktree.

## Red flags

| Thought | Reality |
|---|---|
| "It's a tiny change, I'll do it on `main`" | Every edit gets a worktree. Step 6 is the gate. |
| "The name is taken, I'll reuse that branch" | Add a suffix. The existing branch belongs to some other work. |
| "I'll copy `.env` so tests run" | Report it missing. Secrets stay where the user put them. |
| "That worktree is stale, I'll remove it" | Report it. `/cleanup` checks it's safe to delete. |
| "`gh` failed, so I'll stop" | Note that the overlap check couldn't run, and carry on. |
