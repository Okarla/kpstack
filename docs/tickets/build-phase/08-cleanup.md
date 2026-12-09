# 08: /cleanup removes finished worktrees safely

**Spec:** docs/specs/build-phase.md
**Owner:** Agent
**Depends on:** Nothing (ready now)

## Outcome
`/cleanup` removes worktrees whose work is finished and safe to drop, and reports the rest with reasons. See D-5.

## User stories
- US-6: As a developer, I want finished worktrees removed without losing work, so that stale worktrees don't pile up.

## Acceptance criteria
- [ ] AC-32: It removes a worktree and its branch only when all hold: the branch has commits made in it (its reflog has more than the creation entry); the branch is in `origin/main` or its PR is merged or closed; no uncommitted, untracked or ignored files other than recreatable dependency and build folders (an ignored `.env` counts); no unpushed commits, unless its PR is merged and the branch tip is the PR's merged head (a squash merge leaves those commits off `origin`); no process has its working directory inside it.
- [ ] AC-33: It reports every worktree it kept with the check that failed, and lists worktrees with no PR and no recent commits as idle.
- [ ] AC-34: Must not remove the main checkout or the worktree the session runs in.

## Proof
- S2 scenario run: proves AC-32 to AC-34.

## Context
Use `git branch -D` after removal: squash merges make `-d` refuse. The same removal rule is what `/isolate` reports against (AC-8).
