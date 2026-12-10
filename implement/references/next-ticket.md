# Pick the next ready ticket

Use this when `/implement` runs with no ticket and no description of a change. It ends with one ticket the user confirmed, or with a report of why none is ready. Read tickets only; create no file and run no `/isolate` until the user confirms.

## 1. Find the tickets

- **Local files:** every `docs/tickets/<name>/NN-<slug>.md` at the repo root.
- **GitHub issues:** every open issue whose body has a `**Spec:**` line, which the ticket template puts on every ticket: `gh issue list --state open --limit 200 --json number,title,body`. If `gh` fails, say so and use local files only.

Group the tickets by the spec their `**Spec:**` line names. If open tickets come from more than one spec, list each spec with its count of ready tickets and ask the user which one to work on. If there are no tickets at all, say so and suggest `/to-tickets`.

## 2. Decide which are ready

A ticket is **ready** when all of these hold:

- **Not done.** A local ticket is done when a merged PR's body has its `Ticket:` line. An issue is done when it's closed.
- **Dependencies merged.** Every ticket under "Depends on" has merged, checked with [dependencies.md](dependencies.md).
- **Not taken.** No open PR covers it: `gh pr list --state open --json number,body` finds no `Ticket: <path>` or `Closes #<n>` line for it. No worktree in `git worktree list` has an evidence log, `.artifacts/<slug>/evidence.md`, whose `Ticket:` line names it.
- **Owned by an agent.** A ticket with `**Owner:** Human` needs a person. List it as needing a person and never pick it.

Blocked tickets are the ones that aren't done or owned by a person but fail "Dependencies merged" or "Not taken". Note what blocks each one.

## 3. Pick and confirm

The next ticket is the ready one that comes first in plan order: the lowest `NN` for local files, the lowest issue number for GitHub issues.

Tell the user:

- the ticket you picked, and why: it's ready and first in plan order
- the other ready tickets
- the blocked tickets, each with what blocks it: a dependency that hasn't merged, an open PR or a worktree that already covers it. When a ticket's only blocker is a dependency with an open PR, say so, since the user can stack the ticket on that PR's branch.
- the tickets that need a person

Wait for the user to confirm, then continue with `/implement`'s entry gates for that ticket. If they name another ticket, use theirs.

## 4. No ticket is ready

Say that no ticket is ready, then list each open ticket with what it waits on: the dependency that hasn't merged, the open PR or worktree that covers it, or the person it needs. Stop there. Hand off nothing, and create no worktree.
