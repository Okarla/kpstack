# kpstack

kpstack is a software factory for coding agents: an [`AGENTS.md`](AGENTS.md)
workflow plus a set of agent skills that take work from an idea to a reviewed
pull request. It's written for Claude Code first and uses the portable
`AGENTS.md` + `SKILL.md` format, so Codex and Cursor can load it too.

Inspired by [michaelshimeles/rstack](https://github.com/michaelshimeles/rstack).

## The pipeline

| # | Step | Skill | Comes from |
|---|---|---|---|
| 1 | Grill the idea | `ideate` | kpstack |
| 2 | Spec | `to-spec` | kpstack |
| 3 | Tickets | `to-tickets` | kpstack |
| 4 | Isolate | `isolate` | kpstack, after rstack's `new-feature` |
| 5 | Implement | `implement` | kpstack, after Matt Pocock's `implement` |
| 5 | Test-first build | `tdd` | adapted from [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills/engineering/tdd); `tests.md` and `mocking.md` unchanged, the cycle adds refactor and evidence log entries |
| 5 | Module design | `codebase-design` | adapted from [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills/engineering/codebase-design); `DEEPENING.md` unchanged, adds a kpstack section that keeps the project's architecture and hands the chosen design to `/implement`'s plan |
| 6 | Prove | `prove` | kpstack, after rstack's `evidence-driven-testing` |
| 7 | Review | `review-loop`, `code-review` | kpstack |
| 8 | Open the PR | `open-pr` | kpstack |
| 9 | Clean up | `cleanup` | kpstack |
| – | Writing for humans | `unslop` | vendored from [cursor/plugins (pstack)](https://github.com/cursor/plugins/tree/main/pstack/skills/unslop); body unchanged, frontmatter made agent-invocable |

`AGENTS.md` decides which steps a task needs. A docs fix skips planning and
review; a new feature runs all of them.

## Install

```bash
npx skills add Okarla/kpstack
```

kpstack ships its own `tdd`, `code-review` and `codebase-design`. If you installed Matt Pocock's copies earlier, remove them with `npx skills remove tdd code-review codebase-design`, adding `--global` if you installed them globally, then run `npx skills add Okarla/kpstack` again. In Claude Code, a global skill overrides a project skill with the same name, so while his global copies are installed, `/implement` and `/review-loop` use them instead of kpstack's. His `tdd` leaves refactoring out of the cycle and doesn't write to the evidence log, his `code-review` doesn't label findings Required or Optional, and his `codebase-design` has no kpstack section for `/implement`'s plan.

Then copy [`AGENTS.md`](AGENTS.md) into the root of the repo you want agents
to work in and replace its "Checks in this repo" section. Claude Code reads
`CLAUDE.md`, so add one containing `@AGENTS.md`.

## Usage

This example follows one feature through the pipeline. The project is `todo`, a
small Node command-line app that stores todos in a JSON file. Its checks in
`AGENTS.md` are `npm test` and `npm run lint`. The feature lets the user give a
todo a due date and list the overdue ones.

### Plan the feature

1. **`/ideate`**

   ```
   /ideate I want todos to have due dates
   ```

   The agent asks one question at a time: who uses due dates, why, and what's
   out of scope. When you approve the brief, it saves
   `docs/ideas/due-dates.md`.

2. **`/to-spec`**

   ```
   /to-spec
   ```

   The agent reads the brief and works out the design with you: where the date
   lives in the JSON file, which date formats it accepts, and what
   `todo list --overdue` prints. When you approve the spec, it saves
   `docs/specs/due-dates.md` with user stories, numbered acceptance criteria
   and test seams.

3. **`/to-tickets`**

   ```
   /to-tickets
   ```

   The agent cuts the spec into slices that each work end to end. When you
   approve the plan, it writes one file per ticket, for example:

   - `docs/tickets/due-dates/01-add-with-due-date.md`: `todo add "Pay rent" --due 2026-12-31` saves the date.
   - `docs/tickets/due-dates/02-list-overdue.md`: `todo list --overdue` shows the todos past their date. Depends on 01.

### Build each ticket

Run steps 4 to 8 once per ticket, starting with 01. Ticket 02 can start once
ticket 01's PR is merged. To start it sooner, stack it on ticket 01's branch
once ticket 01's PR is open. From the main checkout's root, run
`git worktree add .worktrees/list-overdue -b feat/list-overdue feat/add-with-due-date`.
`/isolate` keeps that worktree because its branch has the ticket's slug. If
ticket 01's branch gets more commits, rebase ticket 02 onto it before running
`/implement` again.

4. **`/isolate`**, run for you by `/implement`

   You don't type this one. `/implement` runs it first. It checks open PRs
   for overlapping work, then creates the worktree
   `.worktrees/add-with-due-date` on a new branch, `feat/add-with-due-date`,
   from `origin/main`, and installs dependencies from the lockfile. If the
   ticket's worktree already exists, it keeps it.

5. **`/implement`**

   ```
   /implement docs/tickets/due-dates/01-add-with-due-date.md
   ```

   After `/isolate`, the agent works inside the ticket's worktree. It shows a
   plan and waits for your approval. Then, for each acceptance criterion, it
   writes a failing test, makes it pass, refactors, and commits. Each test run
   goes into the evidence log at `.artifacts/add-with-due-date/evidence.md`.

6. **`/prove`**

   ```
   /prove
   ```

   The agent runs the real commands, for example
   `todo add "Pay rent" --due 2026-12-31` and then `todo list`, and records the
   output. Each criterion ends as `passed`, `failed`, or `untested` with a
   reason. For a bug fix, it first reproduces the bug on `origin/main`.

7. **`/review-loop`**

   ```
   /review-loop
   ```

   The agent reviews the branch against the spec and the repo's standards,
   fixes the Required findings, and reviews again. It stops when a round is
   clean or after 5 rounds, and it says which.

8. **`/open-pr`**

   ```
   /open-pr
   ```

   The agent checks the Done list in `AGENTS.md`, rebases onto `origin/main`,
   runs the checks again, pushes, and opens the PR. The PR body comes from the
   evidence log. It gives you the URL and leaves merging to you.

### Clean up

9. **`/cleanup`**

   ```
   /cleanup
   ```

   After you merge the PRs, run this from the main checkout. It removes each
   worktree and branch whose PR is merged and whose work is pushed, and it
   reports every worktree it kept with the reason.

### Tickets in GitHub issues

When `/to-tickets` asks where the tickets go, pick GitHub issues. It opens one
issue per ticket in plan order, so ticket 02's "Depends on" line names ticket
01's issue number, for example #41. It also adds a blocking link between them
on GitHub, and it lists the tickets that are ready to start now.

Pass the issue number to `/implement` instead of a file path:

```
/implement 41
```

- The agent reads the ticket with `gh issue view 41 --comments`, so comments on the issue count as part of the ticket.
- `/isolate` names the branch after a shortened issue title, such as `feat/add-with-due-date`.
- A dependency counts as merged when its issue was closed by a merged PR. An issue closed by hand doesn't count, and `/implement` stops and names it as blocking.
- `/open-pr` writes `Closes #41` in the PR body, so merging the PR closes the issue and unblocks ticket 02.

`/implement` builds one ticket per run. Run it with no argument and it picks
the next ready ticket, the first in plan order, and asks before starting. When
a PR merges, the tickets that depended on it are ready, and `/implement`
checks that before it starts. This needs the `gh` command installed and
logged in; without it, `/implement` asks you which tickets have merged.

### Smaller tasks

`AGENTS.md` decides which steps a task needs.

- **Bug fix**, for example "`todo list` crashes on an empty file": skip planning. Describe the bug to `/implement` instead of passing a ticket, then run `/prove`, `/review-loop` and `/open-pr`.
- **Docs fix**, for example a typo in the README: run `/isolate`, make the edit, run the checks, then `/open-pr`.

`/to-tickets`, `/implement` and `/cleanup` start only when you type them. The
other skills can also start on their own when your request matches them.

## Repo layout

```
AGENTS.md        workflow and multi-agent rules
CLAUDE.md        @AGENTS.md, for Claude Code
<name>/          one folder per skill at the root, e.g. ideation/: SKILL.md,
                 plus references/ or scripts/
```

See [CONTRIBUTING.md](CONTRIBUTING.md) to add a skill.
