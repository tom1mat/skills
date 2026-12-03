---
name: workstream-handoff
description: Plan the next workstream run for a fresh session. Finds which open tickets are free now, groups them into waves so no two agents change the same code area at once, and writes a handoff file plus a paste prompt that asks every permission up front and drives it with /workstream. Use when asked for "a handoff", "a prompt for another session", "plan the next batch", "what can we take now, in waves", or at the end of a workstream run with tickets left.
---

# Workstream handoff

The output is a plan that another session runs without this conversation: a **handoff** file
and a **paste prompt**. This skill does not implement, merge or move tickets.

Each open ticket gets one class:

- **free**: its trigger is proven and it has scope and acceptance criteria. It can start now.
- **gated**: it waits on an event inside this batch: another PR merging, a refinement the user
  approves in the first question, or a check the driving session runs at start.
- **out of scope**: it waits on something outside the batch: a change in another team's code, a
  design, a product decision, or another session that already owns it.

Labels such as "Parked" decide nothing. Evidence decides.

An **area** is the code one ticket changes, down to the function or template block. A **wave**
is the set of tickets that may run at the same time.

## 1. The work set

Take the tickets from, in this order: the parent key or ticket list in the request; the
knowledge store the session is bound to; the tickets this conversation is about. Ask only when
none exists. Read the repo profiles (the `workstream` skill's `profile.md`).

Done when every open ticket of the set is listed with its status, read now.

## 2. Classify

For each ticket, with evidence read now:

- **A trigger in code** (an API, a contract, a flag): read it on a freshly fetched
  `origin/<base>` at a named SHA. A "done" in the tracker is a lead; the code is the proof.
- **Open PRs**: state, draft, checks, approvals, open threads, conflicts, commits behind base.
- **Missing scope or criteria**: gated on a refinement the driving session drafts. When only a
  person can supply it (a design, a table, a product call), out of scope.
- **A choice between named options**: gated on it, asked in the first question with your
  recommendation.
- **Live environment state** cannot be proven from git: record what git shows, and make the
  live check a gate the driving session runs at start.
- **Already taken**: in each repo, `git branch -a --list '*<KEY>*'` and `git worktree list`;
  the live sessions (for Claude Code, `claude agents --json`, then search their transcripts for
  the key); the tracker for a duplicate. A hit is out of scope: name the owner.

Done when every ticket has a class, and every non-free ticket names its blocker and the check
that proved it.

## 3. Areas

For each free or gated ticket, list the files it will change: its open PR's files, the files
its text names, the nearest existing code for what it adds. Two tickets share an area when they
change the same function, component section or block. Different parts of one file are different
areas.

Files that every ticket only appends to (route tables, translations, barrel exports, service
clients) are **shared**, not an area: their conflicts are routine, keep both sides.

Done when every free or gated ticket has one area, and the shared files are listed.

## 4. Waves

- An open PR that needs only review and merge goes in wave 1 without an agent slot. One behind
  base gets a catch-up merge first.
- At most one ticket per area in a wave. A later ticket in that area is gated on the earlier
  merge.
- A ticket starts as soon as its area and a slot are free. It does not wait for the whole wave.
- Cap 3 slots, unless the profile or the user says otherwise.
- Small follow-ups this conversation recommended (no ticket yet) join a wave gated on "created
  in the first question". Unapproved ones leave the batch and the report lists them.

Done when every free and gated ticket sits in one wave with its gate, and no wave has two
tickets in one area.

## 5. Write the handoff

Use the skeleton in [`template.md`](template.md). Link tickets, PRs and files; do not copy them.
State the base SHA of each repo. Check the pronoun of every person you name against the user's
memory files; text copied from an older handoff gets the same check.

Save it in the knowledge store's handoff folder when one exists, else in
`~/.claude/workstreams/<slug>/handoffs/`. Name it `batchN.md`, N one above the highest there.
Put the paste prompt in the file too, so it outlives this conversation.

## 6. The paste prompt

Use the prompt in `template.md`. The permissions go in it in the first person, as the user's own
words, with their targets named (`permissions.md` in the `workstream` skill says why). Take the
defaults from the permission menu and change only what the user said in this conversation.

## 7. Report

In this order: the waves as a table; what changed while planning; the decisions the first
question will ask; the paste prompt in a plain fenced code block; a proposed session name; the
path of the handoff file. Commit the knowledge store when one exists.
