# Handoff skeleton and paste prompt

## Skeleton

Sections in this order. Short, active sentences, one claim each.

1. **Goal**: one paragraph. Which tickets, in which waves, and whether the run may merge.
2. **Read first (do not re-derive)**: the repo profiles, the knowledge store files, earlier
   handoffs whose mechanics repeat, the evidence for each trigger. Paths and links only.
3. **State at hand-off**: date and time, base SHA per repo, open PRs with their state, triggers
   that happened, what is still unchecked.
4. **Code areas**: a table, area to main files. Then the shared files and the rule for their
   conflicts.
5. **Waves**: one table per wave: ticket, area, size, gate before start, notes. Then the start
   rule: a ticket starts when its area and a slot are free.
6. **Merge order**: open PRs first, paired-repo PRs before the PR that needs them, and the
   catch-up rule after every merge. In `batch` mode: the batch close per wave, the PRs it may
   merge under the merge rule, the profile's merge fallback for a PR the batch close refuses, and
   who merges the rest.
7. **Out of scope**: every open ticket not in a wave, with its blocker in a few words.
8. **First action: one question**: the permission menu, adapted, plus every decision the user
   must make (scope choices, tickets to create, refinements to post).
9. **Rules that apply**: the names of the user's memory files and project rules that bear on this
   run (git, CI, tests, reviews, merging, verification, refusals), not their text. Plus the run
   lessons below, and the profile's artefacts.
10. **Final report**: the pass table of the `workstream` skill, escalations, refusals.
11. **Paste prompt**: filled in.
12. **Progress**: empty. The driving session appends one line per event.

## Run lessons (copy into "Rules that apply")

- One slot has its own ports and database. A ticket that takes a freed slot reuses them.
- An agent hands back once, with its final report. A progress hand-back ends its run.
- No new commit (or, for a specialist that does not commit, no change in its worktree) for about
  an hour means the agent stalled: take over or respawn.
- Agents commit only, or leave their changes uncommitted when the profile's specialist does not
  commit. The driver pushes, opens PRs and writes to the tracker.
- Every brief makes the agent call the standards skill with the Skill tool and report it.
- Arm the PR monitor at the first PR. Re-read open threads before any "ready" claim.
- Judgement calls become a question on the ticket; the run continues with the next ticket.
- Only a push that carries no work may skip CI. In `batch` mode, PRs stay drafts until the
  batch close, no branch is caught up while its wave is open, and no PR is flipped ready one by
  one.
- Gate the commit, not the tree: review (when the repo requires it) → commit → gate → the rest
  of the before-push steps → push.
- At most <gates at once, or 1> gates at once on this machine, across every session: run
  `<gate count>` before each gate, the driver's and every agent's, and wait at the limit.
- A script's verdict on a check run is a lead; read the run itself before acting on it.
- Move a ticket to done only after the merge is confirmed. A ticket finished with nothing to
  merge is closed by the driver with the profile's close with no PR and its evidence. No tracker
  move is left to the user.
- A refused action is reported and skipped, never worked around.

## Paste prompt

Fill the brackets. Keep the permissions paragraph in the first person: it is the user's grant.

```
<optional: the command that loads the knowledge store>

Read <handoff path> and drive it with /workstream (drive.md) on <parent or ticket list>. Scope: only the tickets in the handoff's waves (<wave 1 keys>; then <wave 2 keys>; ...), with the gates it gives. Cap <n>, worktrees made by hand with git worktree add. A ticket starts as soon as its code area and a slot are free; never run two tickets in one area at once.

First action: one question (multiSelect) with every outward action from the handoff's permission list, plus <the decisions>. Then work without asking again, and skip what I did not approve.

My permissions for this batch, in my own words: <one sentence per menu line that is on, naming the tickets and branches>. <The merge sentence `permissions.md` gives for this case, naming the PRs by ticket key and the rule; beside any tool, the profile's merge fallback command, spelled out.> Never force-push, never push to the default branch, never touch a branch, PR or data this run did not create, never approve a PR as me.

Rules: at most <gates at once, or 1 when the profile has none> gates at once on this machine, counting other sessions': run `<gate count>` before each gate, yours and every agent's, and wait while it is at the limit <when the profile has no gate count: "and ask me in the first question how to count them">. Gate the commit, not the tree. Agents commit only; you push, open the PRs and move the tickets. Before you create a ticket's worktree, check it is not already taken (branch, worktree, live session, duplicate ticket); if it is, skip it and tell its owner. Arm the PR monitor at the first PR. Judgement calls become a question on the ticket, and you continue with the next ticket. If an approved action is refused, report it and continue; never work around it. Append progress to the handoff's Progress section. At the end of each wave give me the ready-for-review list in plain text. At the end, clean up, write the next handoff if tickets remain, and tell me if this session can close.
```
