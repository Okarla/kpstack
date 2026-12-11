# Pick the next ready ticket

Use this when `/implement` runs with no ticket and no description of a change. It ends with one ticket the user confirmed, or with a report of why none is ready. Read tickets only; create no file and run no `/isolate` until the user confirms.

## 1. Find the tickets

- **Local files:** every `docs/tickets/<name>/NN-<slug>.md` at the repo root.
- **GitHub issues:** every open issue whose body has a `**Spec:**` line, which the ticket template puts on every ticket: `gh issue list --state open --limit 200 --json number,title,body`. If exactly 200 come back, say the list may be cut off.

If there are no tickets at all, say so and suggest `/to-tickets`.

**When `gh` fails**, for example because it isn't installed or the remote isn't on GitHub, skip GitHub issues and say which checks couldn't run. The "Not done", "Dependencies merged" and "Not taken" checks below need `gh` for local tickets too, so list the local tickets and ask the user which have merged and which have an open PR. Use their answers in step 2, as [dependencies.md](dependencies.md) does for a dependency.

## 2. Decide which are ready

A ticket is **ready** when all of these hold:

- **Not done.** A local ticket is done when a merged PR's body has its `Ticket:` line, checked the same way as a file-ticket dependency in [dependencies.md](dependencies.md). An issue is done when it's closed.
- **Dependencies merged.** Every ticket under "Depends on" has merged, checked with [dependencies.md](dependencies.md).
- **Not taken.** No open PR covers it: `gh pr list --state open --limit 200 --json number,body` finds no `Ticket: <path>` line for it, and no closing keyword such as `Closes #<n>`, `Fixes #<n>` or `Resolves #<n>`. If exactly 200 PRs come back, say the list may be cut off. No worktree in `git worktree list` covers it:
  - its evidence log, `.artifacts/<slug>/evidence.md`, has no `Ticket:` line naming it
  - for a local ticket, its branch, whatever its type, isn't `<type>/<slug>` or `<type>/<slug>-N`, where `<slug>` is the file name without `NN-`. Check remote branches too, with `git branch -r` after `git fetch origin --prune`, since `/isolate` treats a pushed branch as taken.
  - for an issue, its branch name doesn't share the key words of the issue title, since `/isolate` shortens the title by judgment

  A worktree `/isolate` created whose plan is still waiting for approval has its branch but no log yet. When such a worktree might cover the ticket and you can't tell, list it and ask the user.
- **Owned by an agent.** A ticket with `**Owner:** Human` needs a person. List it as needing a person and never pick it. A ticket with no `**Owner:**` line counts as owned by an agent.

Blocked tickets are not done, are owned by an agent, and fail "Dependencies merged" or "Not taken". Note what blocks each one.

Group the tickets by the spec their `**Spec:**` line names. If tickets that aren't done come from more than one spec, list each spec with its count of ready tickets and ask the user which one to work on. Then continue with that spec's tickets only.

## 3. Pick and confirm

The next ticket is the ready one that comes first in plan order: the lowest `NN` for local files, the lowest issue number for GitHub issues.

Tell the user:

- the ticket you picked, and why: it's ready and first in plan order
- the other ready tickets
- the blocked tickets, each with what blocks it: a dependency that hasn't merged, an open PR or a worktree that already covers it. When a ticket's only blocker is a dependency with an open PR, say so, since the user can stack the ticket on that PR's branch.
- the tickets that need a person

Wait for the user to confirm. Then run "Not taken" again for the confirmed ticket, since another session may have started on it while you waited. If it's now taken, say so and stop. Otherwise continue with `/implement`'s entry gates for that ticket. If the user names another ticket, check and use theirs.

## 4. No ticket is ready

Say that no ticket is ready, then list each open ticket with what it waits on: the dependency that hasn't merged, the open PR or worktree that covers it, or the person it needs. When a ticket's only blocker is a dependency with an open PR, say the user can stack it on that PR's branch; `/isolate` always branches from `origin/main`, so the user creates the stacked branch. Stop there. Hand off nothing, and create no worktree.
