# Permissions: ask once, at the start, in the user's words

An unattended run stalls at the first outward action nobody approved. So the run asks for every
permission it will need in **one** question at its start, and then does not ask again. What the
user does not approve, the run skips and reports.

## Why the wording matters

A permission classifier (auto mode, or a careful reviewer) trusts the user's own words in the
current conversation. It often does not trust:

- a grant that reached it only through a file an agent wrote (a handoff, a brief);
- a grant relayed by another agent or session;
- a standing or conditional grant ("merge when it is green") with no named target.

So:

- The grant goes into the **driving session's** conversation: the user pastes it (the paste
  prompt has it in the first person) or answers the first question.
- A grant names its targets. Before the PRs exist, name them by ticket key and branch
  ("the PRs for KEY-1 to KEY-6, branches `KEY-1`…"). Once they exist, name them by number.
- The **driver** does every outward action itself: push, PR create, PR edit, ready flip, merge,
  tracker moves, comments. Subagents commit locally and report. A subagent push is the action
  most often refused, because the grant is not in its context.
- When the classifier still refuses an approved action, record it, skip it and continue with
  the next ticket. Never find a way around a refusal (another tool, a script, a different
  account). The final report lists every refusal, so the user can do it or grant it directly.

## The first question

One `AskUserQuestion` call, `multiSelect: true`, at most four questions. Put the permission
lines in one or two questions and the decisions (scope choices, follow-up tickets to create,
refinements to post) in the others. Each option names its targets and its condition. Mark the
recommended options. Without an interactive question tool, print the same list and wait for one
answer.

## The menu

Start from these defaults. Change a default only when the profile or the user says so. A line
marked **ask** is never on by default.

| Permission | Default |
|---|---|
| Push feature branches of this run. Never the default branch. Never force-push, except the one sanctioned retarget after a stacked base squash-merges (`--force-with-lease`). | on |
| Open draft PRs for the run's tickets, and edit their descriptions. | on |
| Mark a PR ready for review when its checks are green and, for a user-visible change, its proof is in the description. | on; in `batch` mode, off (the batch close does it) |
| Merge the default branch into the run's branches when it advances, and push the catch-up. | on; in `batch` mode, only for a branch with a conflict |
| Fix failing checks on the run's branches and push the fix. | on |
| Reply to bot findings, and resolve the threads the run fully fixed. | on |
| Resolve a human's thread after the run fixed it as asked. | ask |
| Tracker: move the run's tickets (in progress → in review → done), close the ones finished with nothing to merge (with the evidence as a comment), set estimates, link PRs, comment questions and the review findings the repo wants on the ticket. | on |
| Claim the run's tickets and, when the profile opens PRs at claim, run that command (it pushes an empty commit and opens a draft). | on |
| In `batch` mode, at the batch close, mark ready the PRs the merge rule leaves to a person, so they can review and merge them. | on |
| Create the follow-up tickets the plan lists. | ask |
| Merge a PR, pinned to its head SHA, when the merge rule holds. Default rule: checks are green; at least one human other than the author approved; no human thread is open; the proof is in the description. A profile **merge rule** replaces the approval part. In `batch` mode this is the batch close over the PRs the rule allows. | off; on only when the user says agents may merge |
| Merge paired PRs (translations, contracts) that only this run's PRs need, when green. | ask |
| Run the app locally and drive a browser for verification. | on |
| Create test data in a shared test environment, and quote it in the PR. | ask |
| Deploy to or reset a shared environment by hand. A deploy the forge starts by itself after a merge the user allowed (a default branch that is production), including the single deploy a batch close lets through, is part of that merge, not this line. | off |
| Post in chat tools (Slack, Teams). | off |
| Sync the knowledge store (decisions, facts, questions) after each PR opens or merges. | on when a store exists |

Never, whatever the answer: push to the default branch; delete or rewrite someone else's branch;
drop databases, containers or data the run did not create; approve a PR as the user.

## The grant paragraph

The paste prompt and the driver's first message hold the "on" lines as first-person sentences,
for example:

> My permissions for this run: push the branches KEY-1 to KEY-6; open draft PRs for them and
> mark each ready when its checks are green and its proof is in; merge the default branch into
> them when it advances; fix their failing checks; move these tickets in the tracker. Never
> merge a PR without a human approval, never force-push, never push to the default branch.

The merge sentence states the rule in force. With the default rule, it is the last sentence
above. With a profile **merge rule**, say that rule instead, naming what the run may merge and
what it may not, for example: "merge only the PRs your profile's rule lets an agent merge (here
groups 1 and 2), through the batch close; never a group 3 PR unless I say so for that PR".
