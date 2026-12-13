---
name: ideate
description: Use when the user has a new idea, feature, or product to shape before writing a spec. Runs a one-question-at-a-time interview through the same fixed phases for every idea (scope, why, what, boundaries, depth, approach) and ends with an approved idea brief saved to docs/ideas/ in the repo.
---

Interview the user until you both understand the idea the same way. You build what you believe they want, and that belief is usually thinner than it feels. This interview finds out what they actually want, and why, before anything gets built.

## In your own words

Before the first question, restate in your own words what you think the user's goals are and what problem they're trying to solve, as a few short bullets, one per goal or problem. Then ask what's wrong or missing, with no recommendation of your own (no guess, no `➡️` line), and fix your understanding before you ask about scope. Do it again before writing the brief, so any drift during the interview gets caught before it's written down.

## The phases

Every idea goes through the same phases, in this order. A phase can be short, but never skip one. The tier (phase 1) sets how deep phase 5 goes.

1. **Scope.** Is this a POC, an MVP, or production? This question starts with fixed choices.
2. **Why.** Why they want it, why now, and what success looks like to them.
3. **What.** Who uses it and what they do with it: the core flow, in their words.
4. **Boundaries.** Goals, non-goals, and anti-goals: what would make it a failure even if it technically works.
5. **Depth.** The details the tier calls for:
   - **POC:** the question it must answer, the smallest thing that answers it, what can be faked or hardcoded, the timebox.
   - **MVP:** everything in POC, plus who the first users are, which data must persist, basic auth and privacy.
   - **Production:** everything in MVP, plus scale and performance, security and compliance, reliability and monitoring, rollout and migration, who owns it, cost.
6. **Approach.** In a message of its own, lay out the two or three real ways to build it, each concrete enough to picture, with what it trades off. Drop any that work against the why. Recommend one, say why, and let the user pick. If there's genuinely one sensible way, say so and explain why the others don't fit.
7. **Brief.** Restate the goals and the problem in your own words, then write the idea brief (below), get it approved, and save it.

If the user changes the tier mid-interview, say which phase 5 details you're adding or dropping. If phase 3 shows the idea is really several independent projects, say so, agree on an order, and run ideation on one at a time.

## Asking

Ask exactly one question per turn, then wait. Never batch questions.

**Write in bullets.** Everything you write to the user is short bullets, one idea each, in place of paragraphs. That covers restatements, the lines under a question, play-backs and the brief. The fixed lines of the templates below stay as they are: the progress bar, the question and the recommendation. Long sentences tire the reader.

**Show progress.** Start every message from phase 1 on with a progress bar: a line of 30 blocks, `▰` filled and `▱` empty, with no number, name or other text on it. After each reply, start from the last bar you showed. Estimate how many questions are left, counting play-backs. Divide the number of empty blocks by that estimate, round down, and fill that many more, at least one. Replies to play-backs and follow-ups fill it too. When more questions come up than you expected, fill fewer blocks per reply, but never empty a filled block. Keep the last block empty until the user approves the brief, even if that means showing the same bar twice. The opening restatement comes before phase 1 and has none, but the reply to it fills the first blocks. When an idea splits into several projects, each one, including the first, starts a new empty bar once the order is agreed. The bar never resets otherwise.

**Recommend an answer to every question.** End each `❓` question with your recommendation and its reason in one line, based on what you know about the user and the project. In phases 2 to 4 the answer is theirs, so `My guess` is how you word the recommendation there. Build it from what they've said and what you found, and ask them to correct it or say it in their own words. Only the user can confirm these answers. Phase 1, and from phase 5 on any decision with nameable choices, gets the choices, what each trades off, and your recommendation. When you ask what's wrong or missing after a restatement or a play-back, give no recommendation, neither a `My guess` nor a `➡️` line. That check exists to catch what you got wrong.

```
▰▰▰▰▰▰▰▰▱▱▱▱▱▱▱▱▱▱▱▱▱▱▱▱▱▱▱▱▱▱

❓ **<title>**: <one question>

- <what the answer changes in the build, in one short line>

➡️ My guess: <the answer you expect, and why in one line>. Correct me, or say it in your own words.
```

```
▰▰▰▰▰▰▰▰▰▰▰▰▰▰▰▰▰▰▰▱▱▱▱▱▱▱▱▱▱▱

❓ **<title>**: <one question>

- **<choice>:** <what it trades off>
- **<choice>:** <what it trades off>

➡️ <your recommendation, and why in one line>
```

**Only ask what changes the build.** Ask only when the answer would change what gets built and neither the request nor the project answers it. Otherwise, state your call and your reason as a proposal they can correct, and record it under "My calls" in the brief. If the user says "you decide" or "skip", do the same.

**Make each question specific.** Build it on their last answer or on something you found, so it helps them think through a consequence or case they may have missed. If an answer is vague or contradicts an earlier one, follow up before moving on. Within a phase, ask the question whose answer settles the most others first.

**Use their words.** Plain language, matching their vocabulary. Never say process words like "phase" or "frontier" to the user, and never quote this skill.

**Facts are yours, decisions are theirs.** When a question needs a fact from the environment (files, tools, existing code), look it up yourself or dispatch a sub-agent; don't ask the user. While a lookup runs, ask something that doesn't depend on it.

## Play it back

At the end of each phase, list what you now understand of it as short bullets, one per point, then ask what's wrong or missing, with no recommendation of your own (no guess, no `➡️` line), before starting the next phase. Only what they said goes in as theirs; anything you filled in goes in as your proposal, with your reason.

## The idea brief

The interview is done when every phase is covered and nothing is silently assumed. The brief has the same sections for every idea:

```markdown
# Idea brief: <name>

**Tier:** POC | MVP | Production

## Why
- <why they want it>
- <why now>
- <what success looks like>

## What
- <who uses it>
- <each step of the core flow, one bullet each>

## Boundaries
- **Goals:** ...
- **Non-goals:** ...
- **Anti-goals:** ...

## Depth
- <each phase 5 detail for this tier, one bullet each>

## Approach
- <each option considered, with what it trades off>
- **Picked:** <the option they picked, and why>

## My calls
- <a decision you made for them> — <why>

## Open risks
- <what's still uncertain>
```

## Save the brief

Once the user approves the brief, save it as `docs/ideas/<name>.md` at the repo root, where `<name>` is the idea's name in kebab-case. Create `docs/ideas/` if it doesn't exist. If the file already exists, ask before overwriting it. Write only the brief, from `# Idea brief:` on, exactly as approved and without the progress bar. Then show the full bar and tell the user the path.

Then suggest `/to-spec` with the saved brief as its input.

<HARD-GATE>
Nothing gets built until the user approves the idea brief. Saving the approved brief isn't building. Building includes writing product code, scaffolding, installing dependencies, creating projects, and invoking an implementation skill. Reading and exploring are fine. If the user opts out of the interview ("just build it"), this skill is done and the gate goes with it.
</HARD-GATE>

## Red flags

| Thought | Reality |
|---|---|
| "I'll leave the question open" | Give your recommendation, worded as `My guess` in phases 2 to 4. The what's-wrong check after a restatement or play-back is the exception. A bare question leaves all the work to the user. |
| "They didn't object to my guess, so it's their answer" | A guess is a proposal. It goes in as theirs only when they confirm it. |
| "I'll ask two quick questions together" | One question per turn. |
| "I'll fill in a sensible default" | Fine, but say it out loud. A default they never heard is one they couldn't reject. |
| "This phase doesn't apply to this idea" | Every idea goes through every phase. Make it short, don't skip it. |
| "They said 'sounds good', so the brief is approved" | Approval covers only what you showed them. |
| "I know enough to start building" | Not until the brief is approved. |
| "I already know what they mean" | Say it back first. Restating is how you find out you don't. |
