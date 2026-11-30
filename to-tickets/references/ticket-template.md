# Ticket template

Local files and GitHub issues use the same body. On GitHub the title goes in `--title`, so leave out the `#` heading and write issue numbers (`#12`) wherever the template says ticket numbers.

```markdown
# <NN>: <ticket title>

**Spec:** docs/specs/<name>.md <!-- or the issue or path the spec came from -->
**Owner:** Agent | Human
**Depends on:** <ticket numbers and titles, or "Nothing (ready now)">

## Outcome
<what a user or caller can do once this merges. Point at the spec's Design sections rather than repeating them.>

## User stories
- US-<n>: <the story, as the spec wrote it>

## Acceptance criteria
- [ ] AC-<n>: <the criterion, as the spec wrote it>
- [ ] AC-<n>: Must not <anti-goal>.

## Proof
- <seam from the spec's Testing decisions>: proves AC-<n>, AC-<n>. Modeled on <existing test the spec names>.

## For the person
<Human tickets only: what the person has to decide, review or provide. Delete for Agent tickets.>

## Context
<anything the builder needs that the spec doesn't say. Delete if empty.>
```

Describe behavior and contracts. File paths and code go stale before someone picks the ticket up. One exception: when a prototype settled a decision in code, such as a schema, a type or a state machine, and prose would be less exact, include just the part that carries the decision and say it came from the prototype.
