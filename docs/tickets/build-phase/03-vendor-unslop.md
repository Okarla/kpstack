# 03: Vendor /unslop

**Spec:** docs/specs/build-phase.md
**Owner:** Agent
**Depends on:** Nothing (ready now)

## Outcome
`/unslop` installs with kpstack, so `/open-pr` and the "Writing for humans" rule can rely on it. See D-11.

## User stories
- US-9: As a kpstack user in another repo, I want the Build skills to work without the companion skills installed, so that kpstack is portable.

## Acceptance criteria
- [ ] AC-39: `unslop/` exists with `SKILL.md` and its upstream `LICENSE`, and the README sources row says vendored instead of planned.

## Proof
- S1 repo checks: proves AC-39.

## Context
Open question from the spec: vendor from rstack's copy or its original source. Follow `CONTRIBUTING.md` step 5.
