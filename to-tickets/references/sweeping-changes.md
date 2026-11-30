# Sweeping changes

A sweeping change is one mechanical edit, such as renaming a field or changing a shared type, that touches so much code that a single ticket would break checks everywhere at once. Plan it as a **parallel change**, so the old and new forms live side by side until every caller has moved:

1. **Add the new form** next to the old one. Nothing breaks. One ticket.
2. **Move the callers** in groups, such as one package or one directory per ticket. Each group depends only on step 1, so groups can run in parallel, and checks keep passing because the old form is still there.
3. **Remove the old form** once no caller uses it. One ticket, depending on every group.

If a group can't pass checks by itself, have every group target one shared branch, then add a final ticket that merges that branch and verifies it, depending on every group. Only the final ticket has to pass checks. Say so in each group's ticket, so the builder knows a failing check there is expected.
