# Standards checklist

Work through the sections in order. The earlier a section comes, the more its findings matter. A rule in the repo's own standards files wins over this list when the two disagree.

## 1. Correctness

- Does each changed function do what its name, its callers and the ticket expect?
- Edge cases: empty input, one item, the largest input, missing or null values, duplicates, time zones and date boundaries.
- Error paths: what happens when a call, a file or the network fails?
- Changed behavior that callers outside the diff still depend on.

## 2. Concurrency

- Shared state read and written without a lock or other guard.
- Races between check and use, such as checking a file exists and then opening it.
- Resources that leak on an early return or an error: files, connections, goroutines, timers.
- Deadlocks from taking locks in different orders.

## 3. Error handling

- Errors caught and dropped, or logged and then ignored.
- Errors that lose the context needed to debug them.
- Errors handled at the wrong level, too low to decide or too high to recover.

## 4. Security

- Input from users, files or the network used in a query, a shell command, a path or HTML without validation or escaping.
- Secrets in code, logs, error messages or committed files.
- Permission checks that are missing or can be skipped.

## 5. Readability and design

- Names that don't say what a thing holds or does.
- Code that doesn't follow the patterns the rest of the repo uses for the same job.
- Code smells, always Optional:
  - **Duplicated code:** the same logic written in two places in the change.
  - **Long function:** a function doing several jobs that each deserve a name.
  - **Feature envy:** a function that uses another module's data more than its own.
  - **Data clump:** the same few values passed together in several places, which want to be one type.
  - **Primitive obsession:** a plain string or number standing in for a concept with its own rules.
  - **Repeated switch:** the same branching on the same value in several places.
  - **Shotgun surgery:** one change that forces edits in many unrelated files.
  - **Speculative generality:** options, hooks or layers that nothing in the ticket needs.
  - **Middle man:** a wrapper that only passes calls through.
  - **Message chain:** a caller walking a long chain of objects to reach what it needs.
- Tests: does each new behavior have a test, and does each test check the behavior rather than the implementation?
