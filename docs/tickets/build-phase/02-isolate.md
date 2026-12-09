# 02: /isolate creates a safe worktree

**Spec:** docs/specs/build-phase.md
**Owner:** Agent
**Depends on:** Nothing (ready now)

## Outcome
`/isolate [task | ticket ref]` puts the agent in a fresh worktree on its own branch from `origin/main`, or keeps the one already assigned. See the spec's D-2, D-3, D-4 and D-5.

## User stories
- US-1: As an agent about to edit a repo, I want a fresh worktree on its own branch from `origin/main`, so that my work never touches `main` or another task.

## Acceptance criteria
- [ ] AC-1: Given the session is already in a linked worktree on a non-`main` branch for this task, `/isolate` keeps it and creates nothing.
- [ ] AC-2: Given a task description, `/isolate` fetches `origin` and creates `.worktrees/<slug>` on `<type>/<slug>` from `origin/main`. `git branch --show-current` inside it prints `<type>/<slug>`.
- [ ] AC-3: Given a ticket reference such as `docs/tickets/x/03-cancel-order.md` for a feature, the branch is `feat/cancel-order`.
- [ ] AC-4: Given the branch or folder name already exists, it appends a short suffix. It never reuses or force-overwrites an existing branch or worktree.
- [ ] AC-5: Before creating, it lists open PRs that touch the same files, and asks only when changes conflict in behavior, depend on unfinished work or ownership is unclear.
- [ ] AC-6: For a code task in a repo with a lockfile, it installs dependencies with the matching package manager. For docs-only tasks or repos without a lockfile it installs nothing and reports what's missing.
- [ ] AC-7: Must not copy `.env` or any other untracked file into the new worktree.
- [ ] AC-8: It lists worktrees that meet the `/cleanup` removal rule and suggests `/cleanup`. It deletes nothing.
- [ ] AC-9: Must not edit files before the branch check passes. Any failed step stops the skill with the error, except `gh` in the overlap check: when `gh` can't run, the report says the overlap check couldn't run.

## Proof
- S2 scenario run: proves AC-1 to AC-9.
- S1 repo checks: the skill is listed and its frontmatter is valid.

## Context
Modeled on rstack's `new-feature`. Once merged, use it to isolate every later ticket.
