# Stale worktrees

A worktree is **stale** when its work is finished and removing it loses nothing. Check each worktree in `git worktree list` except the main checkout (the first entry) and the one this session runs in. It is stale only when all four hold:

1. **Finished:** its branch is in `origin/main` (`git merge-base --is-ancestor <branch> origin/main`), or its PR is merged or closed (`gh pr list --head <branch> --state all --json state`). Squash merges don't show up in the first check, so use the second when `gh` is available.
2. **Clean:** `git -C <path> status --porcelain` prints nothing.
3. **Pushed:** `git log --oneline <branch> --not --remotes=origin` prints nothing: every commit is on some `origin` branch. Skip this check when the PR is merged, since a squash merge leaves the branch's own commits off `origin`.
4. **Unused:** `lsof +D <path>` shows no process. It is slow on large folders; give it one try per worktree.

List a worktree that has no PR and no commit in the last 14 days as **idle**, separately. Idle worktrees are never stale: they may be a running agent or unfinished work.

All of these checks only read. Removing worktrees is `/cleanup`'s job.
