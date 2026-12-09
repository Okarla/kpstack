# Spec: build-phase

**Brief:** none. The idea was agreed in conversation on 2026-12-08:
- **Why:** kpstack covers Plan (`ideate`, `to-spec`, `to-tickets`) but nothing after it. Tickets need a structured way to become reviewed pull requests.
- **Core flow:** a ready ticket goes `/implement` → `/prove` → `/review-loop` → `/open-pr`. `/implement` runs `/isolate` first, and `/cleanup` removes finished worktrees.
- **Direction:** structured, gated skills in the style of rstack (`new-feature`, `code-structure`, `evidence-driven-testing`, its `AGENTS.md` Done list), combined with Matt Pocock's `implement` (ticket-driven TDD at agreed seams, layered checks).

**Tier:** MVP

## Requirements
- **Functional:**
  - kpstack ships six new skills: `isolate`, `implement`, `prove`, `review-loop`, `open-pr`, `cleanup`, plus a vendored `unslop`.
  - The Build skills share one evidence log per task at `.artifacts/<slug>/evidence.md`, gitignored.
  - `AGENTS.md` and `README.md` describe the Build phase with the new skill names, a Done list and the evidence log format. `/ship` becomes `/open-pr`; `/pr` is dropped.
- **Non-functional:**
  - **Portable:** plain `AGENTS.md` + `SKILL.md`, Claude Code first. Each skill still works when a companion skill it calls is missing.
  - **Safe:** never build on `main`, never merge, never plain `--force`, never delete a worktree with unsaved or running work.
  - **Private:** never copy `.env` or other untracked files between worktrees; never record secrets in evidence.

## User stories
1. **US-1 Isolate:** As an agent about to edit a repo, I want a fresh worktree on its own branch from `origin/main`, so that my work never touches `main` or another task. (AC-1 to AC-9)
2. **US-2 Implement:** As a developer, I want an agent to take one ticket to committed, tested code with one plan checkpoint, so that every ticket is built the same way. (AC-10 to AC-16)
3. **US-3 Prove:** As a reviewer, I want before/after evidence for each acceptance criterion, so that I can trust the change works. (AC-17 to AC-21)
4. **US-4 Review loop:** As a developer, I want the agent to review and fix its own diff until it's clean or hits the cap, and report the real outcome, so that I review cleaner PRs. (AC-22 to AC-26)
5. **US-5 Open PR:** As a developer, I want a PR opened only once the Done list holds, with a body built from the evidence log, so that every claim in it is backed. (AC-27 to AC-31)
6. **US-6 Cleanup:** As a developer, I want finished worktrees removed without losing work, so that stale worktrees don't pile up. (AC-32 to AC-34)
7. **US-7 Evidence hand-off:** As an agent running any Build skill, I want one evidence log per task, so that evidence carries from `/implement` to the PR body. (AC-13, AC-19, AC-26, AC-30, AC-36, AC-37)
8. **US-8 Workflow docs:** As someone installing kpstack, I want `AGENTS.md` and `README.md` to match the skills, so that the documented workflow is the one that runs. (AC-35, AC-38, AC-40)
9. **US-9 Missing-skill fallback:** As a kpstack user in another repo, I want the Build skills to work without the companion skills installed, so that kpstack is portable. (AC-16, AC-25, AC-39, AC-41)

## Acceptance criteria

**`/isolate`**
- **AC-1:** Given the session is already in a linked worktree on a non-`main` branch for this task, `/isolate` keeps it and creates nothing.
- **AC-2:** Given a task description, `/isolate` fetches `origin` and creates `.worktrees/<slug>` on `<type>/<slug>` from `origin/main`, where `<type>` is a conventional-commit type (`feat`, `fix`, `docs`, `chore`, ...). `git branch --show-current` inside it prints `<type>/<slug>`.
- **AC-3:** Given a ticket reference such as `docs/tickets/x/03-cancel-order.md` for a feature, the branch is `feat/cancel-order`.
- **AC-4:** Given the branch or folder name already exists, it appends a short suffix. It never reuses or force-overwrites an existing branch or worktree.
- **AC-5:** Before creating, it lists open PRs that touch the same files, and asks only when changes conflict in behavior, depend on unfinished work or ownership is unclear.
- **AC-6:** For a code task in a repo with a lockfile, it installs dependencies with the matching package manager. For docs-only tasks or repos without a lockfile it installs nothing and reports what's missing.
- **AC-7:** Must not copy `.env` or any other untracked file into the new worktree.
- **AC-8:** It lists worktrees that meet the `/cleanup` removal rule and suggests `/cleanup`. It deletes nothing.
- **AC-9:** Must not edit files before the branch check passes. Any failed step stops the skill with the error, except `gh`: when it can't run, the report says what couldn't be checked.

**`/implement`**
- **AC-10:** `/implement` runs `/isolate` with the ticket, or the task description when there's no ticket, before its other gates and works in the worktree it reports. If `/isolate` stops, `/implement` stops.
- **AC-11:** Given a ticket whose dependency hasn't merged (see D-12), it stops and names the blocking ticket, unless the user stacked the branch on that dependency's branch; then it says the PR must wait for the dependency.
- **AC-12:** It shows the plan (criteria restated, files to change, test seams) and waits for approval before changing any file.
- **AC-13:** For each acceptance criterion it records the failing run, then the passing run, in the evidence log, each with the commit SHA.
- **AC-14:** It hard-stops and reports when the same check fails twice in a row, the code contradicts the spec, or the work needs a new dependency or a public API or schema change.
- **AC-15:** It runs the repo's checks (D-15) and commits on the task branch. It exits only when every criterion has a passing test and the checks pass.
- **AC-16:** When `/tdd` or `/codebase-design` isn't installed, it follows its written-out fallback steps and says which skill was missing.

**`/prove`**
- **AC-17:** For a bug fix, it captures the failure on a temporary checkout of `origin/main` and the success on the branch, each labelled with its commit SHA.
- **AC-18:** For a feature, it cites the red run from the evidence log as "before" and captures a runtime "after" (command output, API response or screenshot).
- **AC-19:** Each criterion ends marked `passed`, `failed` or `untested` with a reason in the evidence log. Any `failed` stops the skill.
- **AC-20:** Must not record secrets, tokens or `.env` values in evidence.
- **AC-21:** It removes any temporary checkout it created.

**`/review-loop`**
- **AC-22:** It runs `/code-review` on the diff from `origin/main`, fixes Required findings, re-runs the checks, and repeats until no Required findings remain or 5 rounds have run.
- **AC-23:** At the cap it reports the round count and the findings still open. Must not claim a clean review it didn't get or raise the cap on its own.
- **AC-24:** With `--second-opinion`, after a clean round it runs one Codex review; valid findings start another round within the cap. If Codex isn't available it says so and finishes without it.
- **AC-25:** When `/code-review` isn't installed, it reviews the diff against the ticket's criteria and the `AGENTS.md` review priorities, and says which skill was missing.
- **AC-26:** Each round's findings and what happened to each are written to the evidence log.

**`/open-pr`**
- **AC-27:** When any Done item doesn't hold, it stops and lists the unmet items.
- **AC-28:** It runs `/unslop` over the commit messages it writes, the PR title and the PR body.
- **AC-29:** It rebases onto `origin/main` (or onto the dependency's branch when the user stacked this one on it), re-runs the checks, and pushes with `-u`. A force push uses only `--force-with-lease`, on the task's own branch.
- **AC-30:** The PR body states what changed, how it was tested, the evidence, the review outcome and risks, and has a `Ticket:` line with the ticket path or issue number.
- **AC-31:** It prints the PR URL. Must not merge.

**`/cleanup`**
- **AC-32:** It removes a worktree and its branch only when all hold: the branch has commits made in it (its reflog has a `commit` entry); the branch is in `origin/main` or its PR is merged or closed; no uncommitted, untracked or ignored files other than recreatable dependency and build folders (an ignored `.env` counts); no unpushed commits, unless its PR is merged and the branch tip is the PR's merged head (a squash merge leaves those commits off `origin`); no process has its working directory inside it.
- **AC-33:** It reports every worktree it kept with the check that failed, and lists worktrees with no PR and no recent commits as idle.
- **AC-34:** Must not remove the main checkout or the worktree the session runs in.

**Workflow docs and shared pieces**
- **AC-35:** `AGENTS.md`'s Build section names `/isolate`, `/implement`, `/prove`, `/review-loop`, `/open-pr` and `/cleanup`. No reference to `/ship` or `/pr` remains.
- **AC-36:** `AGENTS.md` has a Done list and an evidence log section matching D-13 and D-14.
- **AC-37:** `.artifacts/` is in `.gitignore`.
- **AC-38:** `AGENTS.md` states where skills find the repo's checks (D-15).
- **AC-39:** `unslop/` exists with `SKILL.md` and its upstream `LICENSE`, and the README sources row says vendored instead of planned.
- **AC-40:** The README pipeline table lists every Build skill.
- **AC-41:** The README has a companion skills section listing `tdd`, `code-review` and `codebase-design` with install commands, and says the Build skills fall back without them.

## Design

### Current state
- Skills at the repo root: `ideate/`, `to-spec/`, `to-tickets/`, each with `SKILL.md`, `LICENSE`, `references/` and `agents/openai.yaml`.
- `AGENTS.md` Build section already names `/isolate`, `/tdd`, `/codebase-design`, `/prove`, `/review-loop`, `/ship` and `/pr`. None of the kpstack ones exist.
- `.gitignore` has `.worktrees/`. Worktrees live at `.worktrees/<topic>`.
- `README.md` lists `unslop` as "vendored (planned)". `CONTRIBUTING.md` sets the vendoring rules.
- `/to-tickets` writes `docs/tickets/<name>/NN-slug.md` or GitHub issues. Local ticket files carry no status.
- The repo has no test suite. Checks: `git diff --check`, `npx skills add ./ --list`, frontmatter, local links.
- Your environment has a built-in `/ship`, which is why the PR step is named `/open-pr`.

### Foundations
N/A: builds on the current `AGENTS.md` + `SKILL.md` format.

### Components and flow
```
ticket ─▶ /isolate ─▶ /implement ─▶ /prove ─▶ /review-loop ─▶ /open-pr ─▶ PR (you merge)
            │            │  ▲ plan OK     │            │              │
            │            ▼               ▼            ▼              ▼
            │      .artifacts/<slug>/evidence.md  ◀── every Build skill appends; /open-pr reads
            └── reports stale worktrees ──▶ /cleanup (you run it)

/implement ─▶ /tdd, /codebase-design   (companions, fallback if missing)
/review-loop ─▶ /code-review, Codex     (companion / optional)
/open-pr ─▶ /unslop                     (vendored)
```
Each skill has an entry gate, numbered steps, hard stops and an exit gate. A skill that stops reports the real state and doesn't hand off.

### Interfaces
- **Invocation:** `/isolate [task | ticket ref]`, `/implement <ticket ref>`, `/prove`, `/review-loop [--second-opinion]`, `/open-pr`, `/cleanup`. A ticket reference is a ticket file path or a GitHub issue number.
- **Evidence log:** D-13.
- **Done list:** D-14.
- **Ticket status:** D-12. `/open-pr`'s `Ticket:` line is what `/implement` searches for.

### Data
- `.artifacts/<slug>/evidence.md` plus large outputs as sibling files. Gitignored, deleted with the worktree by `/cleanup`.
- No change to the ticket template.

### Security, performance, observability
- **Security:** no `.env` or untracked-file copying, no secrets in evidence, no merge, no plain `--force`, no deleting worktrees with unsaved or running work.
- **Performance:** N/A: agent instructions with no runtime load.
- **Observability:** the evidence log and each skill's final report.

### Walking skeleton
N/A: existing repo.

### Tier details
- **MVP:** privacy is covered by the security rules above. Persistence is the evidence log (scratch) and the PR body (permanent). Auth is whatever `gh` and `git` already use.

## Testing decisions
- **Seams:**
  - **S1 Repo checks:** `git diff --check`, `npx skills add ./ --list`, frontmatter `name` matches folder, local links resolve.
  - **S2 Scenario run:** a throwaway git repo in a temp directory with a local bare repo as `origin`. A fresh agent session runs the skill on a scripted task; the test checks git state afterward (`git worktree list`, branch names, files present or absent). Used where real repos would be put at risk or the edge case is hard to hit.
  - **S3 Dogfood run:** the skill runs on the next real kpstack ticket. Its evidence log and resulting PR are the proof.
- **Coverage:**
  - S1: AC-35 to AC-41.
  - S2: AC-1 to AC-9 (`/isolate`), AC-10, AC-11, AC-14, AC-16 (`/implement` runs `/isolate`, stops and fallback), AC-17, AC-21 (`/prove` temporary checkout), AC-32 to AC-34 (`/cleanup`).
  - S3: AC-12, AC-13, AC-15, AC-18 to AC-20, AC-22 to AC-31.
- **Modules under test:** each skill's `SKILL.md` as followed by an agent; `AGENTS.md`; `README.md`.
- **Existing examples:** none in this repo. rstack's `tests/` (pytest around its helper scripts) is the model if scenario runs are scripted later.

## Decisions

### D-1: Six skills, four in Build, with a shared evidence log
- **From:** conversation
- **Options:** four Build skills with a shared log — more hand-offs; three, with `/prove` folded into `/implement` — one big skill, no standalone `/prove`
- **Chosen:** four with a shared log, because the log carries the "before" evidence without merging skills
- **Cost:** more files and hand-off contracts

### D-2: `/isolate` doesn't need tickets
- **From:** conversation
- **Options:** reads tickets and checks dependencies — bigger, needs a no-ticket path; plain git setup with an optional ticket reference for naming
- **Chosen:** the second; the dependency check lives in `/implement`, where the ticket is read
- **Cost:** two skills parse ticket references

### D-3: Naming
- **From:** conversation
- **Options:** `<type>/<slug>`, suffix on collision; always a unique suffix (rstack)
- **Chosen:** `<type>/<slug>` at `.worktrees/<slug>`, matching the repo's history
- **Cost:** rare collisions need handling

### D-4: Worktree setup
- **From:** conversation
- **Options:** verify only; full setup including `.env` copy
- **Chosen:** verify, plus dependency install for code tasks with a lockfile; never copy `.env`
- **Cost:** a first run may need manual env setup

### D-5: `/cleanup` is a separate, strict skill
- **From:** conversation
- **Options:** `/isolate` reports only; separate skill, strict; separate skill that also removes idle worktrees
- **Chosen:** separate and strict; `/isolate` reports and points to it
- **Cost:** idle worktrees need a manual decision

### D-6: One plan checkpoint in `/implement`
- **From:** conversation
- **Options:** checkpoint after planning plus hard stops; checkpoint after each criterion
- **Chosen:** after planning, because wrong plans waste more work than wrong lines
- **Cost:** code-level problems surface later, in review

### D-7: Evidence log is gitignored
- **From:** conversation
- **Options:** `.artifacts/` gitignored, PR body permanent; committed under `docs/evidence/`
- **Chosen:** gitignored; evidence describes one commit and goes stale after merge
- **Cost:** raw logs are lost after `/cleanup`

### D-8: "Before" evidence
- **From:** conversation
- **Options:** always reproduce on `origin/main`; the red test is always enough
- **Chosen:** reproduce for bug fixes, red test for features
- **Cost:** bug fixes need a temporary checkout

### D-9: Reviewer
- **From:** conversation
- **Options:** local `/code-review` only; plus a Codex final pass
- **Chosen:** local, with `--second-opinion` for Codex; cap 5
- **Cost:** one model family by default

### D-10: `/open-pr` replaces `/ship` and `/pr`
- **From:** conversation
- **Options:** own skill under a new name; use the built-in `/ship`
- **Chosen:** own skill, because only it knows the evidence log and Done list
- **Cost:** no CI watching; type the built-in `/ship` for that

### D-11: Missing companion skills
- **From:** spec
- **Options:** vendor all four — name clashes, four copies to maintain; prerequisites plus fallback — thinner behavior without them; hybrid
- **Chosen:** hybrid: vendor `unslop`, treat `tdd`, `code-review`, `codebase-design` as companions with fallback steps
- **Cost:** fallback steps are weaker than the full skills

### D-12: How a ticket counts as merged
- **From:** spec
- **Options:** a status field in ticket files — needs an edit after every merge; derive it from merged PRs
- **Chosen:** derive it: a GitHub issue ticket is merged when it's closed by a merged PR; a file ticket is merged when a merged PR's body has `Ticket: <path>` (`gh pr list --state merged --search "<path> in:body"`). Without `gh`, ask the user. A branch the user stacked on a dependency's open PR branch counts as having that dependency, and its PR waits for the dependency to merge.
- **Cost:** PRs opened without `/open-pr` must add the `Ticket:` line by hand

### D-13: Evidence log format
- **From:** spec
- **Options:** free-form notes — nothing to rely on; fixed sections per skill
- **Chosen:** one Markdown file with a header (task, ticket, branch, base SHA) and sections `Plan`, `Criteria` (table: AC, status, evidence), `TDD runs`, `Runtime evidence`, `Review rounds`, `Checks`. Entries are appended, each stamped with a commit SHA. Long output goes in sibling files that the log links to. The format is documented once in `AGENTS.md`.
- **Cost:** skills must keep to the format

### D-14: Done list
- **From:** spec
- **Options:** per-skill checklists; one list in `AGENTS.md`
- **Chosen:** one list in `AGENTS.md`, checked by `/open-pr`: changes scoped to the task on its own branch; checks pass after rebase; every criterion `passed` or `untested` with a reason; runtime evidence for runtime changes; review outcome recorded (clean, or the real state at the cap); `/unslop` ran; PR body complete with `Ticket:` line; not merged
- **Cost:** none beyond keeping it current

### D-15: Where checks come from
- **From:** spec
- **Options:** the "Checks in this repo" section of `AGENTS.md`; detect from manifests each time
- **Chosen:** the `AGENTS.md` section; if it's missing, detect them from manifests (`package.json` scripts, `Makefile`, ...), confirm once with the user and report them
- **Cost:** repos must keep that section current

## Open questions
- Which upstream to vendor `unslop` from (rstack's copy or its original source), and its licence — answered while building the `unslop` ticket.
- Whether to script the S2 scenario runs (like rstack's `tests/`) — after you've tested the skills.
