# Clean-code pass

Run this in each criterion's refactor step, with the tests green, over the code this criterion added or changed: `git diff HEAD`, plus each new file that `git ls-files --others --exclude-standard` lists, before you commit. Fix what you find, rerun the tests after each fix, and keep behavior the same. If you spot a bug in this criterion's own code, go back to Red: write a test that shows it, then fix it, and record both runs under `TDD runs` against this criterion. A bug in code the ticket didn't write goes in the report.

A rule in the repo's own standards files wins over this list when the two disagree.

## Remove what doesn't earn its place

- **Comments that restate the code.** Keep a comment only when it says why, and match how nearby code is commented.
- **Defensive code on trusted paths.** A null check, try/catch or fallback for a case the caller already rules out hides the real contract. Remove one only when the types or the tests show the case can't happen. Keep checks at boundaries: user input, files, the network.
- **Casts that silence the type checker.** A cast to `any` or `unknown`, or an optional parameter added to make an error go away, hides the type the code actually needs. Fix the type instead.
- **Pass-through wrappers.** A helper or layer that only forwards a call adds a name to learn and buys nothing. Call the thing directly.

## Keep the shape simple

- **Deep nesting.** Return early so the main path reads top to bottom.
- **Special cases bolted onto a shared path.** A new `if`, flag or mode in a flow that is about something else is a design problem. Move the logic behind its own function or the abstraction that owns the concept.
- **Repeated conditionals.** The same check in several places means a missing type or helper.
- **Moved, not removed.** A refactor that spreads the same branches over more files hasn't simplified anything. Prefer the change that removes a branch, a flag or a layer.

## Put it where it belongs

- **A near-copy of an existing helper.** Search the codebase for one before writing it, and reuse it.
- **Logic in the wrong layer.** Feature logic in a shared module, or an implementation detail leaking through an API, goes in the module that owns it.
- **A file past 1,000 lines.** If this change takes a file you write by hand (not a generated file or lockfile) from under 1,000 lines to over it, stop and ask whether to split out a focused module, as in [Stay in scope](#stay-in-scope).

## Stay in scope

Simplify only the code the ticket touches, inside the files the approved plan names.

- When the clean fix for the ticket's own code needs a file the plan doesn't name, new or existing, stop and ask: it changes the plan. It's a hard stop in `SKILL.md`. Use `/codebase-design` for a new boundary the user approves.
- When it needs restructuring outside the ticket's code, leave that code as it is and describe the restructure in the report as a follow-up.

## Credits

Adapted from two MIT-licensed skills in [cursor/plugins](https://github.com/cursor/plugins): `deslop` and `thermo-nuclear-code-quality-review`. The baseline check in `/implement` follows the passing-baseline method of `migrate-oxlint-config` in [cloudflare/oxlint-config](https://github.com/cloudflare/oxlint-config) (Apache-2.0).
