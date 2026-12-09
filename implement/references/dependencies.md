# Has a dependency merged?

A ticket's "Depends on" line names the tickets that must merge first. Check each one.

- **File ticket** (`docs/tickets/<name>/NN-<slug>.md`): it merged when a merged PR's body has its `Ticket:` line.

  ```
  gh pr list --state merged --search "NN-<slug>.md in:body" --json number,title,body
  ```

  Confirm a result's body has `Ticket: docs/tickets/<name>/NN-<slug>.md`; the search also matches mentions.
- **GitHub issue** (`#<n>`): it merged when the issue is closed by a merged PR.

  ```
  gh issue view <n> --json state,closedByPullRequestsReferences
  ```

  `state` is `CLOSED` and the list has a PR.

**Stacked branches.** When the user built this branch on top of a dependency's unmerged branch, that dependency counts as present: find its open PR the same way with `--state open`, and confirm `git merge-base --is-ancestor <its headRefOid> HEAD` succeeds. Say in the report that the dependency is stacked, not merged, so the PR has to wait for it.

If `gh` isn't installed or can't reach the remote, ask the user whether each dependency has merged.
