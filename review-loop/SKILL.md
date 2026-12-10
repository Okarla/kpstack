---
name: review-loop
description: Use when a code or executable workflow change is built and proved, usually after /prove, to review the branch's diff, fix the Required findings and review again until a round is clean or the cap of 5 rounds is hit. Pass --second-opinion to add a final Codex review.
---

Review the branch, fix what the review finds, and repeat. The loop is **clean** when a round's review has no Required findings, the round commits nothing, and the checks pass on that commit. It stops at **5 rounds** whether or not it's clean, and the report says which.

A **round** is one review of the current commit plus the fixes it leads to; a Codex review counts as a round too. A **Required** finding is a correctness, safety or requirement problem; everything else is **Optional**. A Required finding dropped with recorded evidence that it's wrong doesn't count against a round.

## Input

- `--second-opinion`: after the first clean round, also run one Codex review.

## Entry gate

Run `git rev-parse --path-format=absolute --git-dir --git-common-dir` and `git branch --show-current`. The paths must differ and the branch must be non-empty (not a detached HEAD) and not `main`, otherwise point to `/isolate`. Then run the repo's checks (the `AGENTS.md` "Checks" section). If they fail, stop: the branch goes back to `/implement`.

## Steps

1. **Set up.** Open `.artifacts/<slug>/evidence.md` (`<slug>` is the worktree's folder name), creating it in the `AGENTS.md` format if it's missing. The **base** is a branch name: `main`, or the dependency's branch when the log's header says this branch is stacked on it. Run `git fetch origin <base>` at the start of each round. Find the spec: the ticket the log or the latest commit names, and the spec that ticket links.
2. **Review.** Run `/code-review` with `origin/<base>` as its base and the ticket from step 1 as its spec source. If step 1 found no ticket, leave the spec source out, so `/code-review` searches further and asks the user. Pass "no spec" only when the log header has `Ticket: none`. When the user says the task has no ticket, write `Ticket: none` in the header, so later rounds don't ask again. `/code-review` labels each finding Required or Optional.
3. **Weigh each finding.** Check it against the code before acting on it. For one that's wrong, record the evidence (the line, the command output, the spec line) and drop it. Code that is already correct stays as it is.
4. **Fix.** Fix every Required finding that is within the ticket's scope. Fix an Optional one only when it is small and in scope, and never in round 5, where no review would follow; record the rest. A Required finding outside the ticket's scope is a hard stop: record it, and report it to the user.
5. **Check and commit.** Run the repo's checks. If they fail and one more fix doesn't make them pass, stop: that's a hard stop, reported like an out-of-scope finding. Commit the fixes on the task branch, naming what each fixes; write each commit message with `/unslop`.
6. **Log the round.** Under `Review rounds`, write the round number, the commit reviewed, each finding with its label, and what happened to it: fixed (with the commit), dropped (with the evidence) or left open.
7. **Decide.**
   - The round's review had no Required findings left after weighing, the round committed nothing, and the checks pass: the loop is clean. Go to step 8.
   - It had none but you committed Optional fixes: those commits haven't been reviewed. Start the next round, if one remains.
   - Otherwise, if fewer than 5 rounds have run, start the next round at step 2 on the new commit.
   - After round 5, stop. Go to step 9 with the findings still open.
8. **Second opinion.** Only with `--second-opinion`, only once per run, and only if a round remains: run one Codex review of `git diff origin/<base>...HEAD`, through the `codex:rescue` skill or the `codex` CLI, as the next round. Weigh its findings as in step 3. If no Required finding stands and you commit nothing, the loop stays clean. If one does, fix it (steps 4 to 6) and go back to step 7: the loop is no longer clean until a fresh review finds nothing Required. If no round remains for Codex, or Codex isn't available, say so in the log and the report.
9. **Report.** Give the outcome in its first line, exactly one of: **clean after N rounds**, **stopped at the cap with M Required findings open**, or **stopped: Required finding outside the ticket's scope**. Then list the findings still open, those dropped with their evidence, the commits made and the checks run. With Required findings open, hand off nothing; otherwise hand off to `/open-pr`.

## Rules

- The cap is 5 rounds. Raising it is the user's call.
- The outcome line states what the last round's review found. A round that ended with fixes but no fresh review is not clean.

## Red flags

| Thought | Reality |
|---|---|
| "I fixed everything, so it's clean" | Clean means a fresh review found nothing Required. Review again. |
| "One more round will get it" | Five is the cap. Report the real state. |
| "The reviewer is wrong, I'll ignore it" | Record the evidence it's wrong, then drop it. |
| "I'll change this correct code so the finding goes away" | Correct code stays. Record why the finding doesn't apply. |
