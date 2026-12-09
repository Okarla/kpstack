# 06: /review-loop reviews and fixes until clean or capped

**Spec:** docs/specs/build-phase.md
**Owner:** Agent
**Depends on:** 01 (Build-phase workflow in AGENTS.md)

## Outcome
`/review-loop [--second-opinion]` reviews the branch's diff, fixes Required findings and reports the real outcome. See D-9 and D-11.

## User stories
- US-4: As a developer, I want the agent to review and fix its own diff until it's clean or hits the cap, and report the real outcome, so that I review cleaner PRs.
- US-7: As an agent running any Build skill, I want one evidence log per task, so that evidence carries from `/implement` to the PR body.
- US-9: As a kpstack user in another repo, I want the Build skills to work without the companion skills installed, so that kpstack is portable.

## Acceptance criteria
- [ ] AC-22: It runs `/code-review` on the diff from `origin/main`, fixes Required findings, re-runs the checks, and repeats until no Required findings remain or 5 rounds have run.
- [ ] AC-23: At the cap it reports the round count and the findings still open. Must not claim a clean review it didn't get or raise the cap on its own.
- [ ] AC-24: With `--second-opinion`, after a clean round it runs one Codex review; valid findings start another round within the cap. If Codex isn't available it says so and finishes without it.
- [ ] AC-25: When `/code-review` isn't installed, it reviews the diff against the ticket's criteria and the `AGENTS.md` review priorities, and says which skill was missing.
- [ ] AC-26: Each round's findings and what happened to each are written to the evidence log.

## Proof
- S3 dogfood run: proves AC-22 to AC-26.
