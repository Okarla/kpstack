---
name: open-pr
description: Use when a task's change is ready to go out as a pull request, usually after /review-loop. Checks the Done list in AGENTS.md, rebases and re-runs the checks, pushes, and opens the PR with a body built from the evidence log. Never merges.
---

Open the pull request for a finished task, with every claim in its body backed by the evidence log. The skill is **done** when the PR URL is in front of the user and the PR is open, not merged.

## Entry gate

Run `git rev-parse --path-format=absolute --git-dir --git-common-dir` and `git branch --show-current`. The paths must differ and the branch must be non-empty (not a detached HEAD) and not `main`. Otherwise stop and point to `/isolate`.

## Steps

1. **Gather.** Read `.artifacts/<slug>/evidence.md` (`<slug>` is the worktree's folder name) and the ticket it names. Find the **base**, a bare branch name: `main`, or the dependency's branch when the log's header says this branch is stacked on it. If `git ls-remote --exit-code --heads origin <base>` finds no such branch (it merged and was deleted), use `main`. Record the branch's last known remote tip now, before anything fetches: `git rev-parse --verify -q origin/<branch>` (empty if it was never pushed).
2. **Check the Done list.** Go through every item in the `AGENTS.md` "Done" section that applies to this task, and mark each as met or not, with the evidence (a log entry, a command's output). Three items depend on later steps: the checks after the rebase (step 4), "Writing for humans" and the PR body (step 5). Mark those pending. If any other item isn't met, stop and list the unmet items with what's missing.
3. **Commit what's left.** If `git status --porcelain` shows changes, list them. Commit only files that belong to the task, by explicit path; ask the user about anything else. Write each commit message with `/unslop`. Commits made here come after `/review-loop`, so name them as unreviewed under Risks in the PR body.
4. **Rebase and re-check.** `git fetch origin`, then `git rebase origin/<base>`. Resolve a conflict only when you're sure of the result; regenerate a lockfile rather than merging it by hand. Otherwise `git rebase --abort`, stop and report the conflicting files. Then run the repo's checks and record them under `Checks` with the new SHA. If they fail, stop.
5. **Write the PR.** Draft the title (a conventional-commit subject, like the branch's commits) and the body with [references/pr-body.md](references/pr-body.md), from the evidence log. Run `/unslop` over both. Then confirm the pending Done items hold; if one doesn't, stop and say which.
6. **Push.** `git push -u origin <branch>`. If the branch was pushed before and the rebase rewrote it, use `git push --force-with-lease=<branch>:<tip from step 1> --force-if-includes -u origin <branch>`. The explicit tip matters because step 4's fetch updated `origin/<branch>`. `--force-if-includes` also rejects the push when the remote has a commit this branch never had, such as a fixup another worktree's fetch brought in. If the push is rejected, stop and report it. Push only the task's own branch.
7. **Open it.** If `gh pr view <branch> --json state,url,baseRefName` shows `state` `OPEN`, update its body with `gh pr edit <branch> --body-file <file>`, and its base with `--base <base>` if they differ. If it shows `CLOSED`, ask the user before opening a new PR. Otherwise `gh pr create --base <base> --head <branch> --title <title> --body-file <file>`.
8. **Report.** Give the PR URL on its own line, its base, and anything the Done check flagged as `untested`. Merging is the user's decision; leave the PR open.

## Fallbacks

- **No `gh`:** push the branch, then give the user the compare URL (`https://github.com/<owner>/<repo>/compare/<base>...<branch>`) and the PR body to paste. Say the PR isn't open yet.
- **No `/unslop`:** say it's missing and follow "Writing for humans" in `AGENTS.md` by hand: plain words, one idea per sentence, no filler.

## Red flags

| Thought | Reality |
|---|---|
| "The Done list is nearly met, I'll open it anyway" | List what's missing and stop. |
| "The push was rejected, I'll use `--force`" | `--force-with-lease`, on the task's own branch only. |
| "The checks passed before the rebase" | Run them again on the rebased commit. |
| "The user will want this merged" | Merging is theirs to do. Present the URL. |
| "I'll describe the testing from memory" | Every claim comes from the evidence log. |
