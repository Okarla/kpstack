# 09: README lists the Build phase and companion skills

**Spec:** docs/specs/build-phase.md
**Owner:** Agent
**Depends on:** 02 (/isolate), 04 (/implement), 05 (/prove), 06 (/review-loop), 07 (/open-pr), 08 (/cleanup)

## Outcome
Someone reading the README sees the full pipeline and knows which companion skills to install. See D-11.

## User stories
- US-8: As someone installing kpstack, I want `AGENTS.md` and `README.md` to match the skills, so that the documented workflow is the one that runs.
- US-9: As a kpstack user in another repo, I want the Build skills to work without the companion skills installed, so that kpstack is portable.

## Acceptance criteria
- [ ] AC-40: The README pipeline table lists every Build skill.
- [ ] AC-41: The README has a companion skills section listing `tdd`, `code-review` and `codebase-design` with install commands, and says the Build skills fall back without them.

## Proof
- S1 repo checks: proves AC-40, AC-41.
