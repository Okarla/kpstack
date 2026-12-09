# PR body

Build every section from the evidence log; a claim with no log entry behind it stays out. Keep the headings so reviewers find the same thing in the same place on every PR.

```markdown
Ticket: docs/tickets/<name>/NN-<slug>.md
<!-- For a GitHub issue ticket write "Closes #<n>" instead. Leave the line out when there's no ticket. -->

## What changed

<what a user or caller can do now, in a few lines; then the notable changes, one bullet each>

## How it was tested

| Criterion | Status | Evidence |
|---|---|---|
| AC-<n> <the criterion, shortened> | passed / untested: <reason> | <before → after, or the test run; link sibling files by name> |

<the checks run on the final commit, with the SHA>

## Review outcome

<clean after N rounds, or stopped at the cap with M Required findings open, and which. Optional findings left open, one line each.>

## Risks

<what could go wrong after merge, what a reviewer should look at closely, and anything untested>
```

For a docs-only change, "How it was tested" lists the content and link checks instead of the table, and "Review outcome" says no review loop ran.
