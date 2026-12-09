---
name: cleanup
description: Use when finished worktrees pile up, usually after PRs merge or when /isolate reports stale ones. Removes each worktree and branch whose work is merged and safe to drop, and reports every worktree it kept with the reason.
disable-model-invocation: true
---

Remove the worktrees whose work is finished, and only those. A worktree is removed when it passes every check in [references/stale-worktrees.md](references/stale-worktrees.md); everything else stays and gets a reason in the report. Removal can't be undone, so a check that errors or can't run counts as failed.

## Steps

1. **List.** First, before changing directory, record the worktree this session runs in: `git rev-parse --path-format=absolute --show-toplevel`. Then, from the main checkout's root (the first path in `git worktree list`), run `git worktree list --porcelain`. Compare paths after resolving symlinks (`realpath`), since `/tmp` and `/private/tmp` name the same folder on macOS. The main checkout and the session's worktree stay, whatever the checks say. So do worktrees marked `locked` or `prunable`, and any worktree on `main`; report them with that reason.
2. **Sync.** `git fetch origin --prune`, so the checks see current remote branches. If it fails, stop and report the error: stale remote refs can make unpushed work look pushed.
3. **Check.** Run every check in the reference against each other worktree, in order, and record the first one that fails. `gh` failing changes only check 2, as the reference says.
4. **Remove.** For each worktree that passed every check:
   1. Run check 5 (`lsof`) once more, since something may have started there since step 3. Then `git worktree remove <path>`, without `--force`. Git refuses to remove a worktree with changes, which is one more guard.
   2. `git branch -D <branch>`. `-D` is needed because squash merges make `-d` refuse; check 2 already showed the work is in `main` or the PR is closed.

   If either command fails, keep going with the next worktree and report the error against this one.
5. **Find idle worktrees.** Among the kept worktrees, list as **idle** those with no PR (`gh pr list --head <branch> --state all` is empty) and no commit in the last 14 days (`git log -1 --format=%ct <branch>` is older than now minus 1209600 seconds). If `gh` fails, list them as "possibly idle" and say the PR check couldn't run. Idle worktrees stay: they may be a running agent or unfinished work. The user decides.
6. **Report.**
   - **Removed:** path and branch of each.
   - **Kept:** path, branch and the first check that failed (for example "Clean: `.env` is ignored but present", "Pushed: 2 commits not on origin"). The main checkout and this session's worktree are listed as kept by rule.
   - **Idle:** path, branch and the last commit's age.
   - **Couldn't check:** what failed (for example `gh` unavailable) and which check it affected.

## Red flags

| Thought | Reality |
|---|---|
| "It's merged, so it's safe" | Merged is one check of five. Run them all. |
| "`git worktree remove` refused, I'll add `--force`" | The refusal means unsaved files. Keep the worktree and report it. |
| "This one's been idle for months" | Report it as idle. The user removes it. |
| "The check errored, it's probably fine" | An error means kept. |
