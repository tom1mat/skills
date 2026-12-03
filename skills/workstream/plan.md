# Plan a workstream

Turn an agreed plan into a workstream: one parent that holds all shared context, and one child
ticket per PR. Each child must be complete enough that an agent with no conversation history
can implement it.

The plan is already agreed, so write it down and do not reopen it. This phase blocks in exactly
three places:

1. The tracker and repo cannot be found (step 1).
2. No plan can be found (step 2).
3. The preview needs approval (step 6).

Everything else you notice, such as a gap or an edge case, goes into the ticket as an open
question or an assumption. Raise all of these together at the preview.

## 1. Load the profile

Read or build the profile of every repo the plan touches (`profile.md`). It names the tracker,
the base branch, the commands and the verification method that the tickets quote.

When the project has no tracker, or the user does not want these tickets in it, use the file
tracker (`adapters.md`).

## 2. Find the plan

Look for it in this order:

1. The arguments or pasted text.
2. The most recent plan in this conversation, such as a table of PRs or a phased breakdown.
3. A document the user pointed at.

When there is no plan, ask for one. Do not invent it.

Each unit of the plan becomes one ticket. Do not merge, split or add scope silently. When a unit
breaks a slicing rule (step 3), propose the new slice in the preview.

## 3. Slicing rules

- **One ticket is one PR is one reviewable concern.** A reviewer can hold the whole diff in mind.
  When a unit bundles a refactor with a behaviour change, split it.
- **Mechanical changes ride alone.** Renames, moves and dependency bumps get their own ticket,
  marked "No behaviour change".
- **Every merge leaves the default branch deployable.** Add the new code first, unused. Adopt it
  in a later ticket. When a change cannot land in steps, the ticket says how it stays dormant
  (a flag, an unused export, a dark route).
- **Every ticket says how it is verified.** Unit tests always. A user-visible change also names
  the profile's verify method.
- **Dependencies are explicit and few.** Prefer independent tickets, because they run in
  parallel. Write each real dependency as "Blocked by X" and add the tracker link too.
- **Name the code area.** Each ticket names the function, component or block it changes. The
  driver never runs two tickets in one area at the same time (`drive.md` step 2).

## 4. The parent

The parent is the only home of shared context. Children link to it instead of repeating it.

- **Goal**: what this delivers, for whom, and why now.
- **References**: designs, docs, earlier workstreams.
- **Decisions already made**, with evidence (`file:line`, a verified behaviour). Agents must not
  reopen them.
- **Shared conventions**: the repo and base branch, the commands from the profile, and the
  standards skills or files to read. Name the standards; do not copy them.
- **Ticket map**: the ordered children, one line of scope each, with the dependency graph and
  the areas.
- **Out of scope**: what was cut, and why, so nobody adds it back.

## 5. Each child

The bar: an agent that has only this ticket, the parent and the repo can implement it without
one question. Knowledge that exists only in this chat goes into the ticket now, because it is
lost when the session ends.

- **Title**: a verb and a specific outcome. Never "Part 3".
- **Context**: 2–4 sentences. End with "Part of <PARENT> — see it for shared context." A child
  never requires reading a sibling.
- **Scope**: the files to create or change, and what changes in each. Then an **Out of scope**
  line.
- **Area**: the code area from step 3.
- **Implementation notes**: decisions that constrain this ticket, reference code (`file:line`),
  and the conventions that apply.
- **Acceptance criteria**: testable statements. Never "works correctly".
- **Test plan**: the tests to write and the exact commands to run.
- **Dependencies**: "Blocked by <KEY>" or "Independent".
- **Size**: in the tracker's field, or as a line in the text.
- **Done when**: draft PR against the right base with green checks (in `batch` mode: a green
  local gate); tests pass; a user-visible change has its proof in the PR.

Write the prose in the user's register. Code, commands and criteria stay literal.

## 6. Preview, then create

Tickets are visible to the team as soon as they exist. Show a preview and get approval first:
the goal and decisions in a few lines, one line per child (title, area, dependency, size), and
every proposed re-slice.

When the user approves, create the parent first, then the children with the parent's real key,
then the dependency links. Leave tickets unassigned and in their first status. Then write the
real keys into the parent's ticket map. Read every write back (`adapters.md`).

When a workstream for this plan already exists, update it instead of creating duplicates. Ask
before you overwrite a description that a person has edited since.

## 7. Report and continue

End with a table: key, title, area, blocked by, ready now.

When the request also asked for execution ("plan it and ship it"), this report is a checkpoint.
Go straight to `drive.md`. Its first question asks the permissions; do not ask a separate
"shall I start?".

When the request was planning only, stop. Say that the run has not started, and name what
starts it: `/workstream-handoff` for a later session, or `/workstream drive <parent>` now.
