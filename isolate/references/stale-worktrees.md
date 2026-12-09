# Stale worktrees

A worktree is **stale** when its work is finished and removing it loses nothing. Check each worktree in `git worktree list` except the main checkout (the first entry) and the one this session runs in. A worktree on a detached HEAD has no branch to check and is never stale. Any other worktree is stale only when all five hold:

1. **Has work:** `git reflog show --format=%gs <branch>` lists more than one entry. A branch with only its "Created from" entry is a fresh worktree that someone is about to use.
2. **Finished:** its most recent PR is merged or closed (`gh pr list --head <branch> --state all --json number,state,headRefOid`; the highest number decides), or, with no PR, its branch is in `origin/main` (`git merge-base --is-ancestor <branch> origin/main`). If `gh` fails, use only the `origin/main` check and say so.
3. **Clean:** `git -C <path> status --porcelain --ignored` prints nothing, apart from `!!` lines for dependency and build folders that an install or build recreates (`node_modules/`, `.venv/`, `vendor/`, `target/`, `dist/`, `build/`, `__pycache__/`). Any other ignored file, such as a `.env` the user created there, keeps the worktree.
4. **Pushed:** `git log --oneline <branch> --not --remotes=origin` prints nothing. One exception: when the PR is merged and `git rev-parse <branch>` equals its `headRefOid`, the check passes, because a squash merge leaves the branch's own commits off `origin` while their changes are in `main`. A commit made after the merge changes the tip, so the exception no longer applies.
5. **Unused:** `lsof +D <path>` prints nothing (it exits 1 when no process uses the folder, which here means "unused"). It is slow on large folders: give it one try, and treat a timeout or any other error as "in use".
