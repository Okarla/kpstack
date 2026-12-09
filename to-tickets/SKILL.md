---
name: to-tickets
description: Use when an approved spec needs to be split into tickets, usually right after /to-spec saved one to docs/specs/. Cuts the spec's user stories into thin end-to-end slices, each with its acceptance criteria, test seams and dependencies. Ends with an approved ticket plan written to docs/tickets/, exported as Markdown for another tracker, or opened as GitHub issues.
disable-model-invocation: true
---

Turn an approved spec into tickets that agents can take one at a time. A ticket is a **slice**: one piece of behavior a user or caller can see, built through every layer it needs (data, logic, interface, tests), that works and can be checked as soon as it merges. Each ticket then goes through Build in the repo's `AGENTS.md` on its own: isolate, build, prove, review, ship.

## Input

Read the spec from `docs/specs/<name>.md` at the repo root. `/to-spec` saves it there once the user approves it. If the user passed a path, an issue number or a URL along with `/to-tickets`, read that instead, including the issue's comments. If several specs could match, ask the user which one to use. Read the whole spec before you start.

The spec is approved and stays as written: its stories, criteria, design and decisions. If the code contradicts the spec, or a story can't be cut into slices without changing a decision, ask the user. Never settle it yourself.

If there's no spec, tell the user and suggest running `/to-spec` first, since tickets take their acceptance criteria and test seams from it. If they'd rather work from a plan in the conversation, slice that, and mark every criterion as written by you so the user checks it.

## Steps

1. **Map the spec onto the code.** Check the spec's "Current state" against the code it describes. Use the terms in `CONTEXT.md` and follow the ADRs in `docs/adr/` if the repo has them. Look for **groundwork**: a refactor that changes no behavior but makes the slices smaller or safer. Groundwork is its own ticket, and the slices it helps depend on it.
2. **Cut the slices.** Follow [Slicing](#slicing). For each ticket, record what it **depends on**: the tickets that must merge before work on it can begin. A ticket that depends on nothing is ready now.
3. **Trace every criterion.** Each user story belongs to at least one ticket. Each acceptance criterion, "must not" criteria included, belongs to exactly one ticket. Each ticket names the seams from the spec's Testing decisions that will prove its criteria. Anything left unassigned is a gap: give it to a ticket or ask the user about it.
4. **Present the plan.** Show the tickets as a numbered list, ordered so every ticket comes after the ones it depends on. For each ticket:
   - **Title:** what it delivers, in a few words.
   - **Owner:** Agent (an agent can build, prove and ship it alone) or Human (it needs a person for a decision, a review or access only they hold). Aim for Agent.
   - **Depends on:** ticket numbers, or none.
   - **Outcome:** what a user or caller can do once it merges.
   - **Covers:** its user stories and acceptance criteria (US-2; AC-3, AC-4).

   Then review the plan with the user, one question per turn: is any ticket too big or too small, is each dependency necessary, should any tickets be combined or divided. Show the updated plan after every change, until the user approves all of it.
5. **Publish.** Once the user approves, follow [Publish the tickets](#publish-the-tickets).

## Slicing

- **Behavior, not layers.** A ticket delivers something a user or caller can do. "Add the orders table" is a layer and never a ticket by itself; "a customer can cancel an unshipped order" is a slice.
- **One sitting.** An agent starting a clean session with only the ticket and the repo can finish it. If it couldn't, cut it smaller.
- **Start thin.** The first ticket is the smallest piece that works from end to end. Later tickets build on it.
- **Only necessary dependencies.** Ticket B depends on A only when B can't start until A merges. Every unneeded dependency makes work wait that could run in parallel.
- **Groundwork first.** It comes before the slices it helps.

A **sweeping change** doesn't fit these rules: one mechanical edit, such as renaming a field or changing a shared type, that touches so much code that no small ticket can merge with passing checks. Plan it with [references/sweeping-changes.md](references/sweeping-changes.md).

## Asking

Ask one question per turn, then wait. Look up facts yourself (files, existing tests, the remote); don't ask the user for them. When a question has choices you can name, give the choices, what each trades off and your pick:

```
❓ **<title>**: <one question>

- **<choice>:** <what it trades off>
- **<choice>:** <what it trades off>

➡️ <your pick and why, in one line>
```

## Publish the tickets

Ask where the tickets go, and recommend one:

- **GitHub issues** when `git remote -v` points at GitHub and the team tracks work there.
- **Markdown export** when the team tracks work in another tool, such as Jira or Linear.
- **Local files** otherwise.

Write each ticket with [references/ticket-template.md](references/ticket-template.md). Read it when you start publishing.

- **Local files:** one file per ticket at `docs/tickets/<name>/<NN>-<slug>.md` at the repo root, using the spec's `<name>`. Number them from `01` in plan order. Create the folder if it doesn't exist. If tickets for this spec already exist, ask before overwriting them.
- **Markdown export:** one self-contained file per ticket, shaped for import into another tracker. Follow [references/markdown-export.md](references/markdown-export.md).
- **GitHub issues:** open one issue per ticket with `gh issue create`, in plan order, so each "Depends on" line can name real issue numbers. Also record each dependency as a GitHub blocking link: `gh api --method POST repos/<owner>/<repo>/issues/<n>/dependencies/blocked_by -F issue_id=<id>`, where `<id>` is the database id of the issue it depends on, from `gh api repos/<owner>/<repo>/issues/<that issue> --jq .id`. If that call fails, keep the "Depends on" line and tell the user. Label Agent tickets `agent-ready` and Human tickets `needs-human` when the repo has those labels.

The spec and any parent issue stay as they are.

Then list what you published, with paths or URLs, and name the tickets that are **ready now** because everything they depend on has merged. Each one goes through Build on its own, starting with `/implement`, which runs `/isolate` first.

<HARD-GATE>
No tickets published and no code until the user approves the plan. That covers product code, scaffolding, branches for the tickets, or invoking an implementation skill. Reading code and the spec is fine.
</HARD-GATE>

## Red flags

| Thought | Reality |
|---|---|
| "One ticket per layer is cleaner" | A layer on its own does nothing anyone can check. Cut by behavior. |
| "This ticket is big, but it's one story" | If an agent can't finish it in one clean session, cut it smaller. |
| "B probably needs A" | Add the dependency only when B can't start until A merges. |
| "I'll tweak this criterion so it fits the ticket" | Criteria stay as the spec wrote them. Ask about the mismatch. |
| "Most criteria are covered" | Every criterion belongs to exactly one ticket. Check them all. |
| "The tests are obvious, no need to name seams" | Name the spec's seams that prove each criterion. |
| "I'll add file paths so the agent knows where to look" | Paths go stale. Describe behavior and point at the spec. |
| "They approved the first plan, I'll publish my edits" | Show the updated plan and get it approved again. |
