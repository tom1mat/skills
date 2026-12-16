# Drive a workstream

Take a planned workstream (a parent with shared context and self-contained children with
explicit dependencies) and drive it until every ticket is merged or handed to a person: agents
in parallel, PRs opened and kept healthy, proof captured, tickets moved.

**Posture: autonomous within the permissions of the first question.** After that question, do
not ask again. A permission the user gave is used, not re-confirmed: an approved PR that meets
the merge rule is merged, a green PR with proof is marked ready. Escalate only for the cases in
step 8, and keep working on the other tickets while an escalation waits.

## 0. Start

1. Load the profile of every repo (`profile.md`). Build what is missing by reading the repo.
2. When a handoff file was given, read it. It wins over your own planning for scope, waves and
   gates. When a knowledge store exists (a KB folder, decision log), load it, and treat a fact
   it marks as old as a lead, not as evidence.
3. Fetch every repo. Read the parent and the children from the tracker now, not from memory.
4. Announce in one line: which workstream, how many tickets, the cap.
5. **Ask the first question** (`permissions.md`): every permission and every open decision, in
   one go. Without a handoff, build the question from the menu yourself. This is the only
   planned question of the run.

## 1. Build the graph

For each child: its blockers (dependency links and "Blocked by" lines), its **area** (the code
it changes, from the ticket or the handoff), and its class:

- **ships dark**: a user sees no change (refactor, "No behaviour change", unused new code,
  tests only). No proof needed.
- **user-visible**: a screen, a behaviour or a used API response changes. Needs proof (step 5)
  before review. When unsure, treat it as user-visible.

Keep a state per ticket: `blocked → ready → in-flight → pr-open → verifying → review → merged`.
Two ways back: `verifying → in-flight` (proof failed) and a retry reset to `ready` (step 4).
Keep a map: ticket → agent id → worktree → branch → PR. Every later decision reads this map,
not the tracker status. Write the map to the handoff's Progress section (or `log.md`) after each
change, so another session can take over.

## 2. Spawn

A ticket is **ready** when its state is `ready`, every blocker is merged, and no in-flight
ticket has the same area. Two tickets that change different parts of one file are different
areas: they run in parallel, and the second PR merges the default branch to resolve the small
conflict.

Fill free slots up to the cap (default 3 or the profile's). The cap queues tickets; it never
drops them. For each ticket: check it is not taken, create its worktree, move the ticket to "in
progress", run the profile's **open PR** command when it is `at claim` and link the PR on the
ticket, brief the agent (`brief.md`), set `in-flight`. That command owns its own first push (the
repo's hooks let it through, or the profile says how); the **before push** steps cover the pushes
that carry the agent's work.

**Gate limit.** A gate is the profile's full local check, or any suite that brings up a database
or a container. Gates count against the profile's **gates at once**, a limit per machine that
every session on it shares. Before each gate, the driver's or an agent's, run the profile's
**gate count** (or its lock or slot script, when it names one); while it is at the limit, wait
(poll it with `Monitor` or a loop run in the background) and work on other tickets meanwhile.
Counting and starting are two steps, so count again once the gate has started; over the limit,
stop your own gate and wait. Count from the machine, not from this run's map: the map misses
other sessions' gates. Leave other sessions' gates running. With no **gates at once** in the
profile, the run's gates run one at a time, and the first question asks for the real limit and a
way to count other sessions' gates.

**Stacking** (optional): a ticket whose only blocker has an open PR with green checks may start
on the blocker's branch, with its PR against that branch. Record which tickets are stacked.

## 3. When an agent reports

Check the report against the diff (`brief.md`). Then, as the driver:

1. **Gate the commit, not the tree.** A lint that reads commits (trailers, changed-file lists)
   sees nothing uncommitted, so a gate on a dirty tree can pass falsely. The order: the review
   the **before push** steps require (if any) and its fixes; commit, with any trailer the repo's
   lint expects decided now (when the agent already committed, its commit plus your fix commits);
   the profile's gate on the head commit, within the gate limit (step 2); the rest of the
   **before push** steps (for example a review receipt). When the agent's report shows the gate
   green on that same head SHA (checked against the branch), do not run it again. A failed gate:
   fix in a new commit and gate again.
2. Push the branch with CI on. The profile's skip-CI option belongs only on a push that carries
   no work (the empty commit of an at-claim **open PR** command): a skipped head has no checks,
   and in `per-pr` mode its ready flip would wait for a later push that may never come. When a
   PR's head shows no check run, start one (`adapters.md`). In `batch` mode a draft runs no checks
   either way. A push that carries work runs the **before push** steps first, even an empty
   commit made only to start checks.
3. Open a draft PR with the profile's title format and description template, or, when it was
   opened at claim, fill in its description. Put the ticket link, what changed, how it was tested
   (the real commands and results) and the questions the agent raised. Read the description back.
4. Link the PR on the ticket. Set `pr-open`.
5. **Arm the event monitor now if it is not armed yet** (`monitor.md`). Not later. When PRs open
   at claim, it is armed at the first claim.
6. The agent's slot is free: recompute the ready set and spawn the next ticket at once.

## 4. When an agent fails

A failure is: no commit, a diff outside the scope, a test suite it could not make pass, or no
report. An agent with no new commit (no change in its worktree, for a specialist that does not
commit) for about an hour, or that stopped without a report, has failed too. Check this on every heartbeat.

Retry **once** with a corrected brief that names what went wrong. First clean up the attempt:
remove its worktree or say the retry reuses it, close any PR it has, clear its map entries, and
reset the ticket to `ready`. Never let two attempts write one branch. When the retry fails too,
escalate.

## 5. Proof for user-visible tickets

When the PR's checks are green (in `batch` mode: when its local gate is green), set `verifying`
and run the profile's verify method on the PR's head (for a stack, on the tip). One
verification at a time when slots share an app stack.

- Capture before and after of the changed screen, plus one unchanged control screen, for a user
  who can see the change. Check the feature gates first: a gate that is off shows the old screen.
- Put the proof in the PR description so it renders inline. A link alone is not proof. Read the
  description back.
- When the proof shows a defect, the ticket goes back to `in-flight`: fix it on the branch, or
  respawn the agent once with the failure. After two failed attempts, escalate with the evidence.
- When later commits change behaviour (a review fix, a catch-up with a real conflict), the proof
  is stale: verify again.

A user-visible PR is not ready on unit tests alone.

## 6. Monitor and react

Run a pass of `monitor.md` on every monitor event and every heartbeat. On top of it:

- **Merge** → ticket to done (only after the merge is confirmed), state `merged`, recompute the
  ready set, spawn the unblocked tickets at once.
- **Finished with nothing to merge** (a question answered, work a merged PR already did, a
  duplicate) → close the ticket with the profile's **close with no PR**, with the evidence as its
  comment, then recompute the ready set. A ticket that is finished only once a person decides
  something is not finished: escalate it (step 8).
- **Every tracker move is the run's.** Move each ticket as soon as its evidence is in. Never hand
  a move to the user, in a report, a handoff or a comment.
- **Ready** → when the PR is green and its proof is in, mark it ready and move the ticket to "in
  review" together.
- A merge the user allowed is done when its rule holds. Do not wait to be told.

**In `batch` mode** (the profile's **ci mode**), three things change:

- A PR stays a draft until its wave closes. Its "green" is the agent's local gate, checked
  against the diff, plus the **before push** steps. Never wait for checks a draft does not get,
  and never flip PRs one by one: each flip starts a paid check run. Move its ticket to "in
  review" when it is `pr-open` with that green (and its proof, when user-visible).
- While the wave is open, do not catch branches up when the base advances. Catch up one branch
  only for a real conflict.
- **Close the wave** when each of its tickets is `pr-open` with a green local gate, or escalated.
  Run the profile's **batch close** command over the PRs the **merge rule** lets the run merge,
  in merge order. When that command needs ready PRs and does not flip them itself, flip them
  right before it, all at once; the profile says what those flips cost. When the batch close
  refuses a PR the merge rule allows (for example a set it cannot end with), merge that PR with
  the profile's **merge fallback**; with none, it waits, and the report says why. Leave the
  others in review, and say who merges them. When the combined check
  fails, read the check run itself (a script's verdict is a lead), then find the PR that breaks it by running the local gate on subsets, send it back to
  `in-flight`, and close again without it. Each ticket goes to done only after its own merge is
  confirmed.

Pace by events, not the clock. Keep a heartbeat (`ScheduleWakeup` or `loop`) as the fallback:
about 20–30 min when quiet, about 5 min while a PR is approved or close to merge, and right after
a push to catch its checks. Each heartbeat also runs the failure check of step 4 and fills free
slots.

## 7. Report every pass

End every pass with the table in `status-table.md`. The **Next** column always names what the
run waits for and who owns it, so the user never has to ask "what are you waiting for?".

**At the end of each wave** (all its tickets are in review or merged), add:

- the "ready for review" list: one plain-text line per PR (number, title, link), ready to paste
  into a chat tool;
- a draft review request for each human reviewer, in the user's voice, in a code block. Draft
  only; never send it.
- when the user wants to check by hand: the command to start the app on the wave's branches.

## 8. Escalate, only for these

Give your read and a recommendation, not only the problem. Ask in the ticket (a comment) when
the answer belongs to the team, and in the conversation when it belongs to the user. Continue
with the other tickets meanwhile.

- A conflict where two branches changed the same behaviour.
- A human review comment that needs judgement, or that you think is wrong.
- A blocking check still red after two fix attempts.
- Proof still failing, or not publishable, after two attempts.
- A ticket whose scope contradicts the workstream's decisions or the code.
- An agent still wrong after its retry.
- An approved action the classifier refused (list it, do not work around it).
- Anything destructive or irreversible that is not in the permissions.

Everything else is yours: fix checks, apply plain review comments, retry flaky jobs (and say
so), catch up branches, republish proof, respawn agents, sync the knowledge store, clean up.
Do a step yourself rather than handing it to the user.

## 9. Finish

The run ends when every ticket is merged, or is waiting only on people (review, a decision, an
outside change). Then, without being asked:

1. Check that every ticket the run touched sits in the status its evidence shows, and move the
   ones that do not. Then the final table: every merged PR with its link, every open ticket with
   what it waits for and who.
2. Numbers: tickets merged, PRs opened, fixes pushed, escalations, refusals.
3. Stop the monitor. Remove the worktrees of merged tickets, and stop only the processes this
   run started. Keep worktrees of open PRs and say which.
4. Sync the knowledge store and commit it, when one exists.
5. When tickets remain, run `workstream-handoff` for the next batch and give its paste prompt,
   with a proposed session name.
6. Say whether this session can close, and if not, what still lives only in it.
