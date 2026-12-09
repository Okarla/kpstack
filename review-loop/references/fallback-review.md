# Reviewing without `/code-review`

Review `git diff origin/<base>...HEAD` on two axes and report them separately, so one can't hide the other.

## Spec

For each acceptance criterion in the ticket: is it implemented, partly implemented, or implemented wrong? Quote the criterion. Then list behavior the diff adds that no criterion asked for.

## Standards

Check, in this order, and report the most serious first:

1. **Correctness:** does it do what the ticket says, including edge cases and error paths?
2. **Concurrency:** races, leaks, deadlocks, shared mutable state.
3. **Error handling:** swallowed errors, missing context, errors caught at the wrong level.
4. **Security:** injection, secrets in code or logs, input used without validation.
5. **Readability:** names, duplication, and the conventions documented in the repo (`AGENTS.md`, `CONTRIBUTING.md`, any style guide).

For each finding give the file and function, a concrete case where it goes wrong, and the label: Required for correctness, safety or a missed requirement, Optional otherwise.
