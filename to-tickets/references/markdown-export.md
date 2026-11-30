# Markdown export

Use this when the tickets go to a tracker this skill can't publish to directly, such as Jira or Linear. The user imports the files or pastes them in. Each file has to make sense without the repo, because the tracker can't open the spec or the other tickets.

## Files

Write to `docs/tickets/<name>/export/` at the repo root, using the spec's `<name>`, unless the user names another folder. Create the folder if it doesn't exist. If files for this spec already exist there, ask before overwriting them.

- One file per ticket: `<NN>-<slug>.md`, numbered from `01` in plan order.
- One `index.md` listing every ticket in that order, as a table with ID, title, owner and depends-on. The user creates the tickets in this order so each ticket exists before the tickets that depend on it.

## Ticket file

Each file starts with YAML frontmatter that holds the fields a tracker maps to its own fields. The body follows the template in [ticket-template.md](ticket-template.md), with the changes listed below.

```markdown
---
id: <name>-<NN>
title: <ticket title>
owner: Agent | Human
labels: [agent-ready] # or [needs-human] for Human tickets
depends_on: [<name>-<NN>] # or []
spec: docs/specs/<name>.md
---

## Outcome
...
```

Changes to the template:

- **No `#` heading and no Spec, Owner or Depends on lines.** The frontmatter carries them, and trackers take the title from a separate field.
- **Refer to other tickets by their `id`** (`checkout-03`), never by file name or issue number. The IDs stay stable through the import, so the user can match them to the tracker's keys.
- **Summarize the spec, don't just point at it.** Where the template points at a Design section, add one to three sentences that state the decision, then name the spec path and section so anyone with repo access can read the rest. User stories and acceptance criteria are already written out in full.

## After writing

List the files you wrote. Tell the user to create the tickets in `index.md` order, then link the dependencies in their tracker using each ticket's `depends_on`.
