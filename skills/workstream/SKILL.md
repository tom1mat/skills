---
name: workstream
description: Run a multi-PR effort as one workstream, in any repo and tracker. Plans an agreed plan into a parent plus self-contained tickets, then drives them with parallel agents in worktrees through PRs, checks, proof, review and merge, asking every permission once at the start and acting alone after. Use when work is too big for one PR, when asked to "plan this into tickets", "run the workstream", "implement these tickets in parallel", "plan it and ship it", or to drive a handoff from /workstream-handoff. Not for a single small change.
---

# Workstream

A workstream is one effort that ships as several PRs. This skill has two phases. Each has a
reference file. Read the reference for your phase before you act.

| You are | Read |
|---|---|
| Turning an agreed plan into a parent and tickets | `plan.md` |
| Driving existing tickets to merged PRs | `drive.md` |
| Doing both ("plan it and ship it") | `plan.md`, then `drive.md` without a stop between them |

## What it does without asking

The run asks **one** question at its start: every permission and every open decision, at once
(`permissions.md`). After that it works alone. It pushes the run's branches, opens and updates
PRs, fixes checks, merges the default branch in, replies to bots, moves tickets, and merges only
when the user allowed it under a strict rule. It escalates only real judgement calls, and keeps
working on the other tickets while one waits.

It never pushes to the default branch, never approves as the user, never works around a refused
action, and never deletes what it did not create.

## Files

| File | Holds |
|---|---|
| `profile.md` | The per-repo facts (forge, tracker, commands, CI, verify, specialists, slots). Built once per repo, then reused. |
| `adapters.md` | GitHub/GitLab and Jira/Linear/Trello/GitHub/GitLab/file-tracker commands for each action. |
| `permissions.md` | The first question, the permission menu, and why the grant must be in the user's words. |
| `plan.md` | Planning: slicing rules, the parent, the ticket template, preview and create. |
| `drive.md` | Driving: graph, areas, spawn, react, proof, escalation, finish. |
| `brief.md` | What every implementation agent is told, and how its report is checked. |
| `monitor.md` | One pass over the open PRs, and the event monitor. |
| `status-table.md` | The table at the end of every pass. |

To plan the next batch for a fresh session, use `/workstream-handoff`.

## Project rules come first

The user's `CLAUDE.md`, the repo's `CLAUDE.md` / `AGENTS.md` and the user's memory files win over
this skill where they are stricter. Before the first question, read the ones about git, CI,
reviews, merging, tests and verification, and name them in the briefs.

Four **method fields** of the profile (`profile.md`) replace this skill's defaults even where the
repo's rule is less strict, because the repo owns them: the CI mode, when the PR opens, the steps
before a push, and the merge rule.
