# The pass table

End every pass with this table. One row per ticket of the run, in merge order: stacked bases
first, then independent PRs, then blocked and unstarted tickets in their future position.

| # | Ticket | Area | State | PR | Checks | Review | Proof | Next |
|---|---|---|---|---|---|---|---|---|

- **State**: one of `blocked`, `ready`, `in-flight`, `pr-open`, `verifying`, `review`, `merged`,
  `skipped`, `escalated`.
- **PR**: number and link. Write `draft` after the number while the PR is a draft.
- **Checks**: `green`, `red: <job>`, `running`, `queued`, or `—`. Read them for the head SHA. In
  `batch` mode, a draft before its batch close shows `local green` or `local red`.
- **Review**: approvals by whom, and open human threads as a count, for example
  `1 approval (Ana), 2 open`.
- **Proof**: `in`, `missing`, `stale`, or `n/a` for a ticket that ships dark.
- **Next**: the one action that moves the row, and who owns it (`run` or `user`).

Under the table, in this order:

1. **Needs you**: one line per escalation, with the run's read and a recommendation.
2. **Refused**: each approved action the classifier refused, with its target.
3. **This pass**: what changed (agents spawned, fixes pushed, catch-ups, merges, replies).

The final pass adds every merged PR with its link, and every ticket the run did not finish with
its reason.
