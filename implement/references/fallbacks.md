# Fallback for a missing companion skill

## Without `/codebase-design`

When a criterion needs a new boundary or a shared operation:

1. Follow the boundaries the codebase already has: its services, repositories and transaction boundaries win.
2. Keep business rules (what the product flow means) apart from operations (how to call a provider, run a command, talk to the database).
3. Extract only an operation repeated in this ticket, and name its concrete benefit first. One caller is no reason to extract.
4. Move one caller at a time, and run the checks before moving the next.
