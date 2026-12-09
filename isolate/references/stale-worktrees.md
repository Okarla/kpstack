# Stale worktrees

A worktree is **stale** when its work is finished and removing it loses nothing. Check each worktree in `git worktree list` except the main checkout (the first entry) and the one this session runs in. It is stale only when all five hold:

1. **Has work:** `git reflog show --format=%gs <branch>` lists more than one entry. A branch with only its "Created from" entry is a fresh worktree that someone is about to use.
2. **Finished:** its PR is merged or closed (`gh pr list --head <branch> --state all --json state`), or, with no PR, its branch is in `origin/main` (`git merge-base --is-ancestor <branch> origin/main`).
3. **Clean:** `git -C <path> status --porcelain` prints nothing.
4. **Pushed:** `git log --oneline <branch> --not --remotes=origin` prints nothing. When the PR is merged, this check passes anyway: a squash merge leaves the branch's own commits off `origin`, but their changes are in `main`.
5. **Unused:** `lsof +D <path>` shows no process. It is slow on large folders; give it one try per worktree.
