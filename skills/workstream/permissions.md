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
| Push feature branches of this run, with CI on (only a push that carries no work may skip it). Never the default branch, never a force-push: stacked branches catch up by merge (`monitor.md` step 5). | on |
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
| Merge a PR, pinned to its head SHA, when the merge rule holds. Default rule: checks are green; at least one human other than the author approved; no human thread is open; the proof is in the description. A profile **merge rule** replaces the approval part. In `batch` mode this is the batch close over the PRs the rule allows, and the profile's **merge fallback** for a PR the batch close refuses. | off; on only when the user says agents may merge. With a profile **merge rule** that lets agents merge, recommended on in the first question, still the user's call |
| Merge paired PRs (translations, contracts) that only this run's PRs need, when green. | ask |
| Run the app locally and drive a browser for verification. | on |
| Create test data in a shared test environment, and quote it in the PR. | ask |
| Deploy to or reset a shared environment by hand. A deploy the forge starts by itself after a merge the user allowed (a default branch that is production), including the single deploy a batch close lets through, is part of that merge, not this line. | off |
| Post in chat tools (Slack, Teams). | off |
| Sync the knowledge store (decisions, facts, questions) after each PR opens or merges. | on when a store exists |

Never, whatever the answer: push to the default branch; delete or rewrite someone else's branch;
drop databases, containers or data the run did not create; approve a PR as the user.

## The grant paragraph

The paste prompt and the driver's first message hold the grant in the first person: one sentence
for every menu line that is on (an **ask** line only when the user turned it on), each naming its
targets; then the merge sentence; then the "never" sentences. Before you give it, read it against
the menu line by line. A line that is on but missing from the grant is a refusal waiting to
happen. For example, a `per-pr` run with the default rule, where the user lets agents merge:

> My permissions for this run: claim KEY-1 to KEY-6 and move them in the tracker (in progress,
> in review, done after the merge); close the ones finished with nothing to merge, with the
> evidence; link their PRs, set their estimates, and comment questions and review findings on
> them. Push the branches KEY-1 to KEY-6; open draft PRs for them, edit their descriptions, and
> mark each ready when its checks are green and its proof is in; merge the default branch into
> them when it advances and push the catch-up; fix their failing checks and push the fix; reply
> to bot findings on them and resolve the threads you fully fixed. Run the app locally and drive
> a browser to verify them. Sync the knowledge store after each PR opens or merges. Merge each
> of these PRs, pinned to its head SHA, once its checks are green, a human other than its author
> approved, no human thread is open and its proof is in. Never deploy or reset a shared
> environment by hand, never post in chat tools, never force-push, never push to the default
> branch, never touch a branch, PR or data this run did not create, never approve a PR as me.

### The merge sentence

It names the PRs (by ticket key, by number once they exist) and the rule in force. When it names
a tool (a batch close script), it also spells out the profile's **merge fallback** command. The
classifier reads a grant that names one tool as "only through that tool", so a PR the tool
refuses would stay unmerged. When the fallback is refused too, the PR waits for the user, and the
report says so.

| Case | Merge sentence |
|---|---|
| Default rule, the user lets agents merge | "Merge each of the PRs for KEY-1 to KEY-6, pinned to its head SHA, once its checks are green, a human other than its author approved, no human thread is open and its proof is in." |
| Default rule, the user merges | "Leave every merge to me: mark the PRs ready and tell me." |
| A profile **merge rule** | That rule, naming what the run may merge and what not: "Merge the PRs for KEY-1 to KEY-4 that your profile's rule lets an agent merge (here groups 1 and 2), through the batch close, or with `<the fallback command>` for one the batch close refuses; never a group 3 PR unless I say so for that PR." |
