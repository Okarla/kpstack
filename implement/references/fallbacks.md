# Fallbacks for missing companion skills

## Without `/tdd`

For each criterion:

1. Write one test that drives the behavior through the seam the ticket names, the way a user or caller would. Assert on what comes out, not on how the code is arranged inside.
2. Run it. It must fail, and the failure must be the missing behavior, not a typo, an import error or a broken fixture. Fix the test until it fails for the right reason.
3. Write the least code that makes it pass. Run it again.
4. Clean up with all tests green, using the clean-code pass in [clean-code.md](clean-code.md). Run the tests after each change.

One test at a time. Never write several tests ahead of the code.

## Without `/codebase-design`

When a criterion needs a new boundary or a shared operation:

1. Follow the boundaries the codebase already has: its services, repositories and transaction boundaries win.
2. Keep business rules (what the product flow means) apart from operations (how to call a provider, run a command, talk to the database).
3. Extract only an operation repeated in this ticket, and name its concrete benefit first. One caller is no reason to extract.
4. Move one caller at a time, and run the checks before moving the next.
