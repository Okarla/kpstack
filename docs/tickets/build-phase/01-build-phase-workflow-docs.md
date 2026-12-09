# 01: Build-phase workflow in AGENTS.md

**Spec:** docs/specs/build-phase.md
**Owner:** Agent
**Depends on:** Nothing (ready now)

## Outcome
An agent reading `AGENTS.md` sees the new Build phase: the skill names, the Done list, the evidence log format and where to find the repo's checks. Every Build skill ticket points at these instead of redefining them. See the spec's Components and flow, D-13, D-14 and D-15.

## User stories
- US-7: As an agent running any Build skill, I want one evidence log per task, so that evidence carries from `/implement` to the PR body.
- US-8: As someone installing kpstack, I want `AGENTS.md` and `README.md` to match the skills, so that the documented workflow is the one that runs.

## Acceptance criteria
- [ ] AC-35: `AGENTS.md`'s Build section names `/isolate`, `/implement`, `/prove`, `/review-loop`, `/open-pr` and `/cleanup`. No reference to `/ship` or `/pr` remains.
- [ ] AC-36: `AGENTS.md` has a Done list and an evidence log section matching D-13 and D-14.
- [ ] AC-37: `.artifacts/` is in `.gitignore`.
- [ ] AC-38: `AGENTS.md` states where skills find the repo's checks (D-15).

## Proof
- S1 repo checks: proves AC-35 to AC-38.

## Context
Built by hand: no Build skill exists yet. Keep the existing "If a skill isn't installed, follow the step's description directly" rule.
