# 07: /open-pr opens an evidence-backed PR

**Spec:** docs/specs/build-phase.md
**Owner:** Agent
**Depends on:** 01 (Build-phase workflow in AGENTS.md), 03 (Vendor /unslop)

## Outcome
`/open-pr` checks the Done list, then pushes and opens a PR whose body comes from the evidence log. It never merges. See D-10, D-12 and D-14.

## User stories
- US-5: As a developer, I want a PR opened only once the Done list holds, with a body built from the evidence log, so that every claim in it is backed.
- US-7: As an agent running any Build skill, I want one evidence log per task, so that evidence carries from `/implement` to the PR body.

## Acceptance criteria
- [ ] AC-27: When any Done item doesn't hold, it stops and lists the unmet items.
- [ ] AC-28: It runs `/unslop` over the commit messages it writes, the PR title and the PR body.
- [ ] AC-29: It rebases onto `origin/main` (or onto the dependency's branch when the user stacked this one on it), re-runs the checks, and pushes with `-u`. A force push uses only `--force-with-lease`, on the task's own branch.
- [ ] AC-30: The PR body states what changed, how it was tested, the evidence, the review outcome and risks, and has a `Ticket:` line with the ticket path or issue number.
- [ ] AC-31: It prints the PR URL. Must not merge.

## Proof
- S3 dogfood run: proves AC-27 to AC-31.

## Context
Named `open-pr` because a built-in `/ship` already exists. The PR body template lives in this skill's `references/`.
