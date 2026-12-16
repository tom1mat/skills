# Keep the PRs healthy

The driver's monitor pass. It runs on every monitor event and every heartbeat, over the run's
current PR set (read from the ticket → PR map, so new PRs are always in it). Commands are in
`adapters.md`.

Within the permissions the user gave, a pass acts without asking: it fixes checks, merges the
default branch in, replies to bots and resolves the threads it fixed. It never acts on a human
comment that needs judgement.

## Arm the event monitor at the first PR

Do this when the first PR opens, not later. Without it, a merge or a human comment waits for
the next heartbeat.

Use the harness `Monitor` tool (or a background polling script) on a loop of about 60 s. Emit
one line per event that needs action:

- a PR merged or closed;
- the checks of a head SHA reached a final state;
- a new comment (the comment count changed);
- the base branch changed (a retarget);
- a conflict appeared;
- the default branch advanced;
- a new PR for one of the run's ticket keys.

Run one monitor per run. When the PR set grows past its pattern, restart it with the wider
pattern. Stop it when the run ends.

## One pass, per PR

Read the state first. Handle merges before anything else.

1. **Merged**: move the ticket to done (after the merge call or event says merged, never
   before). Retarget each PR stacked on it (step 5). Recompute the ready set in the driver.
2. **Closed, not merged**: stop tracking it, and say so.
3. **Currency** (in `batch` mode, only for a PR that shows a conflict; the batch close catches up
   the rest): when the default branch advanced, or the PR shows a conflict, merge the default
   branch into the PR branch and push. Merge, never rebase a branch a reviewer reads. Do this in
   every repo of the run, paired repos too. Skip a branch an agent is still writing; catch it up
   when the agent lands. A catch-up that needed a real conflict resolution makes the proof stale
   (`drive.md` step 5). Two PRs that change one shared append-only file (route table,
   translations, barrel exports) conflict after the first merge: keep both sides.
4. **Checks**: read the checks of the head SHA. Green means every blocking job passed; read the
   allowed-to-fail flag from the forge instead of assuming it. For a red blocking job, read its
   log, classify it (code bug, stale test, lint, flaky), fix the cause on the branch, run the
   test locally with the profile command, commit and push. Retry a job only when it is flaky,
   and say so. A job that the profile lists as red in a known time window is retried after the
   window. A "tests passed" summary is not green: read the errors line too. A script's verdict
   on a check run is a lead: read the run itself before you act on a failure it reports.
5. **Stacks**: after a stacked base merges, retarget each child to the default branch, merge the
   default branch into the child and push (this catch-up is allowed in `batch` mode too: the
   child has no other way onto the default branch). In a conflict on lines the base PR changed,
   keep the child's side: the child already holds the base's work, plus its own changes on top.
   A conflict with any other change on the default branch is a real conflict: resolve it as in
   step 3. The run never force-pushes, stacks included. Skip a child an agent is still writing;
   catch it up when the agent lands.
6. **Comments**: read every page of threads. Track the newest note of each thread, not only
   open or resolved: a reply in an open thread is a new comment.
   - Bots and static analysis: fix clear findings; skip what the base branch already has;
     answer unclear ones in the thread. A quality gate you cannot read: do not guess twice. Ask
     the user for the rule.
   - Humans, straightforward and sensible (typo, missing test, rename, small guard): fix, test,
     push, reply what you did. Resolve only if the user's permissions allow it.
   - Humans, judgement or disagreement: do not act. Escalate with your read and a
     recommendation.
   - Write replies in the user's voice. When a voice skill is installed, load it first.
7. **Ready flip**: a draft PR becomes ready when its checks are green and, for a user-visible
   change, its proof is in the description. Move the ticket to "in review" at the same time. In
   `batch` mode, skip this step: the batch close takes the drafts (`drive.md` step 6).
8. **Merge**, only when the user allowed it and the merge rule holds. The default rule: green
   checks on the head SHA, at least one human approval from someone other than the author, no
   open human thread, proof in. A profile **merge rule** replaces the approval part only. Re-read
   the threads and the head SHA in the same turn, then merge pinned to that SHA. In `batch` mode
   the batch close does the merging (`drive.md` step 6).

Report with the table in `status-table.md`.
