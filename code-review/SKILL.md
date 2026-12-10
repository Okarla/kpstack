---
name: code-review
description: Use when a branch's changes need reviewing against their ticket and the repo's standards, including each round of /review-loop. Reviews the diff on two separate axes, spec and standards, and labels every finding Required or Optional with its file and a failure scenario. Reports only; fixes nothing.
---

Review one diff on two axes and keep them apart:

- **Spec:** does the change do what its ticket and spec asked, and nothing else?
- **Standards:** is the change correct, safe, and written the way this repo asks?

A change can pass one axis and fail the other, so each axis gets its own reviewer and its own report. The review is **done** when both reports are in front of the reader, every finding carries a label, and no file has changed.

## Input

- **Base:** the branch, commit or tag to compare against. Without one, use the branch named on the `Base:` line of the evidence log header (`.artifacts/<slug>/evidence.md`, where `<slug>` is the worktree's folder name), not the commit recorded beside it. Without a log, use `main`.
- **Spec source**, optional: a ticket path, a spec path, an issue number, or "no spec". `/review-loop` passes the ticket, or "no spec" when the task has none.

## Steps

1. **Pin the diff.** A branch base always compares against its remote copy, since local branches go stale: for a branch `<b>` or `origin/<b>`, run `git fetch origin <b>` and use `origin/<b>` as `<base>`. For example, `main` becomes `origin/main`. If the fetch fails, stop and report it: an old `origin/<b>` gives a wrong diff. Use a commit or tag as given. Confirm the base resolves with `git rev-parse <base>`. The diff is `git diff <base>...HEAD`, plus uncommitted changes (`git diff HEAD`) and new files (`git ls-files --others --exclude-standard`) when the working tree isn't clean. List the commits with `git log --oneline <base>..HEAD`. Stop and report if the base doesn't resolve or the diff is empty.
2. **Find the spec.** Take the first source that exists:
   1. the spec source the caller passed
   2. the `Ticket:` line in the evidence log header
   3. a `Ticket: <path>` or `Closes #<n>` line in the commit messages, or in the body of the branch's PR (`gh pr view --json body`). If `gh` fails or the branch has no PR, go on to the next source
   4. a file under `docs/tickets/` or `docs/specs/`, in any subfolder, whose name contains the branch's slug, the part after `<type>/`

   Read a ticket file whole. Read an issue with `gh issue view <n> --comments`. Then read the spec the ticket links. If the evidence log has a `Plan` section, read it too: the criteria the user approved there win over the ticket's where they differ. If none of these sources exist, ask the user. When the caller passed "no spec", or the user says there is none, skip the Spec review, report "no spec" under its heading, and run only the Standards review.
3. **Find the standards.** List every file that says how code in this repo is written: `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, style guides, `CONTEXT.md` and decisions in `docs/adr/`. Note the linters and formatters configured in the repo; the review skips what they enforce.
4. **Review both axes in parallel.** Start two subagents with fresh context, in the same message, and wait for both. Give each the diff commands, the commit list, and its brief:
   - **Spec reviewer:** the ticket, the spec and the approved `Plan` if there is one, and the brief in [Spec brief](#spec-brief).
   - **Standards reviewer:** the list of standards files, the full text of [references/standards.md](references/standards.md), and the brief in [Standards brief](#standards-brief).

   Without subagents, run the Spec review first and write its report, then run the Standards review. Keep the two reports separate either way.
5. **Report.** Print `## Spec`, then `## Standards`, each with its Required findings first, as the reviewers wrote them. Don't merge, move or re-rank findings between the axes. End with one line per axis: the count of Required and Optional findings, and the worst Required finding, or "none".

## Spec brief

> Check the diff against the ticket's acceptance criteria. Where the approved Plan differs from the ticket, check against the Plan. For each criterion, say whether it is implemented, partly implemented, implemented wrong, or missing, and quote it. A criterion that is partly implemented, implemented wrong or missing is Required. So is a broken "Must not" criterion. Then list behavior in the diff that no criterion asked for; it is Optional unless it changes a public API, a data schema or a dependency the ticket doesn't mention, which is Required. Give each finding in the finding format. Under 400 words. Edit nothing.

## Standards brief

> Review the diff with the checklist in standards.md, in its order, and against the repo's standards files. For each finding, cite the checklist item or the standards file and rule it breaks. Skip anything a configured linter or formatter enforces. Give each finding in the finding format. Under 400 words. Edit nothing.

Both reviewers use this **finding format**:

```
- [Required|Optional] <file>:<function or line>: <what is wrong>
  Fails when: <the input or state, and the wrong result it gives>   (Required only)
  Fix: <one line>
```

**Required** means a correctness, safety or security problem, a missed or broken requirement, or a break of a rule a standards file states as a must. Everything else is **Optional**, including every code smell. A Required finding without a failure scenario is Optional.

## Rules

- The review is read-only. Fixing is the caller's job: `/review-loop` weighs each finding and fixes the Required ones.
- Report what the reviewers found. A finding you doubt stays in the report with your doubt beside it.

## Red flags

| Thought | Reality |
|---|---|
| "One reviewer can cover both axes" | One axis hides the other. Two reviewers, two reports. |
| "This is minor, I'll fix it while I'm here" | Report it. The review changes no file. |
| "There's no ticket, so I'll skip the review" | Ask for the spec. With none, run Standards alone and say so. |
| "This smell is bad enough to be Required" | Smells are Optional. Required needs a failure scenario. |
