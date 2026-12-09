# 05: /prove records before/after evidence

**Spec:** docs/specs/build-phase.md
**Owner:** Agent
**Depends on:** 01 (Build-phase workflow in AGENTS.md)

## Outcome
`/prove` gives every acceptance criterion a recorded result, with real before/after evidence for runtime changes. See D-8 and D-13.

## User stories
- US-3: As a reviewer, I want before/after evidence for each acceptance criterion, so that I can trust the change works.
- US-7: As an agent running any Build skill, I want one evidence log per task, so that evidence carries from `/implement` to the PR body.

## Acceptance criteria
- [ ] AC-17: For a bug fix, it captures the failure on a temporary checkout of `origin/main` and the success on the branch, each labelled with its commit SHA.
- [ ] AC-18: For a feature, it cites the red run from the evidence log as "before" and captures a runtime "after" (command output, API response or screenshot).
- [ ] AC-19: Each criterion ends marked `passed`, `failed` or `untested` with a reason in the evidence log. Any `failed` stops the skill.
- [ ] AC-20: Must not record secrets, tokens or `.env` values in evidence.
- [ ] AC-21: It removes any temporary checkout it created.

## Proof
- S2 scenario run: proves AC-17, AC-21.
- S3 dogfood run: proves AC-18, AC-19, AC-20.

## Context
Modeled on rstack's `evidence-driven-testing` assertion rules, without its screen recording. Video stays optional.
