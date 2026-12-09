---
name: prove
description: Use after building a change that alters runtime behavior, usually after /implement, to capture evidence that each acceptance criterion holds. Reproduces a bug on origin/main before showing it fixed, and records every criterion as passed, failed or untested in the evidence log.
---

Show that the change works when it runs, not only that its tests pass. Every acceptance criterion ends with a status in the evidence log: `passed`, `failed`, or `untested: <reason>`. The proof is **done** when no criterion is `failed`, every `passed` one points at its evidence (a before and an after capture, or for a docs-only change its check result), and the repo's checks pass.

## Entry gate

Run `git rev-parse --path-format=absolute --git-dir --git-common-dir` and `git branch --show-current`. The paths must differ and the branch must be non-empty (not a detached HEAD) and not `main`. Otherwise stop and point to `/isolate`.

## Steps

1. **Load the criteria.** Open `.artifacts/<slug>/evidence.md`, where `<slug>` is the worktree's folder name. Take the criteria from its `Criteria` table. If there's no log, as with a bug fix that skipped `/implement`, create one in the `AGENTS.md` "Evidence log" format and take the criteria from the ticket, or from the user's bug report with each one marked as written by you.
2. **Pick the kind of change.**
   - **Bug fix:** the ticket or task fixes behavior that is wrong on `main`, or the branch type is `fix`.
   - **Feature:** new behavior that `main` doesn't have.
   - **Docs only:** no runtime behavior changed. Run the content and link checks, record them under `Checks`, mark each criterion `passed` or `failed` by its check result, and skip to step 7.
3. **Pick a capture for each criterion.** Use the way a user or caller meets the behavior: command output for a CLI, the HTTP response for an API, a screenshot for a UI. A test run counts only when the behavior has no runtime path outside tests. Video is optional; take it only when the user asks or a screenshot can't show the behavior.
4. **Capture before.**
   - **Bug fix:** reproduce the failure on `origin/main`:
     1. `git fetch origin main`, then `d=$(mktemp -d); echo "$d"; git worktree add --detach "$d" origin/main`. Keep the printed path: step 7 removes it.
     2. Install dependencies there from the lockfile if the reproduction needs them.
     3. Run the capture, save its output, and label it with `git -C <that path> rev-parse --short HEAD`.

     If the failure doesn't reproduce on `origin/main`, stop: the fix may be for a different problem. Remove the temporary checkout as in step 7, then report what you ran and what you saw.
   - **Feature:** cite the criterion's red run from `TDD runs` in the log. `main` has nothing to show for new behavior. With no red run recorded, mark the criterion `untested: no red run recorded` after the after capture.
5. **Capture after.** Run the same capture in the task's worktree and label it with `git rev-parse --short HEAD`. Before trusting a running server, find its process with `lsof -i :<port>` and confirm with `lsof -a -p <pid> -d cwd` that it runs from this worktree.
6. **Record.** Under `Runtime evidence`, add each criterion's before and after with their SHAs; put long output in a sibling file and link it. Update its status in `Criteria`:
   - `passed`: the after capture shows the behavior the criterion describes.
   - `failed`: it doesn't. Record it, remove any temporary checkout as in step 7, then stop and report what you saw against what the criterion says.
   - `untested: <reason>`: the capture couldn't run, for example it needs access only the user has. Say what would prove it.
7. **Clean up and check.** Remove each temporary checkout you created: `git worktree remove --force <path>`, then `git worktree prune`. `--force` is safe here because only this skill wrote to that checkout. Run the repo's checks and record them under `Checks`.
8. **Report.** List each criterion with its status and its evidence, then hand off to `/review-loop`, or straight to `/open-pr` for a docs-only change, which skips review. With any `failed` criterion, hand off nothing.

## Rules

- Evidence shows a real run of this commit. Each capture comes from a command you ran or a screen you looked at, labelled with the commit it ran against.
- Keep secrets out of evidence: no `.env` values, tokens, keys or customer data in captures or screenshots. Replace any that appear with `<redacted>` before saving.

## Red flags

| Thought | Reality |
|---|---|
| "The tests pass, that's proof" | Tests are the red/green runs. Proof is the behavior running the way a user meets it. |
| "I can't reproduce it on `main`, but my fix looks right" | Stop and report. The bug may be somewhere else. |
| "This criterion is hard to capture, I'll mark it passed" | Mark it `untested` with the reason. |
| "The output has a token in it, but it's only a log" | Redact it before saving. |
