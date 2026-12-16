# The agent brief

The brief is the agent's whole world. It has not seen this conversation. Write it so the agent
can work cold, and so its report is easy to check.

## Choose the agent

- Use the profile's **specialist** subagent type for the ticket's stack, directly. Do not spawn
  an orchestrator agent that spawns its own background agents: a nested orchestrator hands back
  early, and its children are lost.
- With no specialist, use `general-purpose`. Name the standards files it must read.
- Use a cheaper model for implementation agents (pass `model`, for example `sonnet`). The
  driver keeps the expensive model for judgement.
- Run each agent in the background, in its own worktree.

## Worktrees

Create the worktree yourself, in the main checkout: `git worktree add <path> -b <branch>
origin/<base>`. Do not use a tool that binds the whole session to one worktree. Then run the
profile's **worktree** steps (submodules at the pinned commit, env files, dependency install).
Give each worktree its own dependency folder. A dependency folder shared by symlink can be
emptied by an install in another worktree.

Right before `git worktree add`, check the ticket is not taken: a branch or worktree with its
key in any repo of the run, an open PR that names the key (`gh pr list --search <KEY>`: branches
may be named by feature), an assignee or member on the ticket, a live session that works on it,
or a duplicate ticket. When it is taken, skip it, and tell the owner session if you can reach it.

## The brief, in this order

1. **The ticket**: key and full text. Then the parent's goal, decisions and shared conventions,
   copied word for word.
2. **Where**: the worktree path, the branch (the ticket key, or the profile's naming), the base,
   and the slot's ports and database from the profile.
3. **Standards**: "Before you write code, call `<standards skill>` with the Skill tool, read the
   references for the files you touch, and say in your report that you did." A reference the
   agent is only told about goes unread.
4. **Commands**: the profile's test, lint, format and typecheck commands, exactly as CI runs
   them. Commit, then run them on the commit (a lint that reads commits misses uncommitted
   changes); fix in a new commit and run them again. Report the head SHA they passed on. Before
   each gate (the full check, or any suite that brings up a database or a container), run the
   profile's **gate count** and wait while it is at **gates at once**, re-running the count in a
   loop run in the background: the limit is per machine, shared with other sessions. When the profile's specialist does not commit, its runs are a working
   check, still within the limit; the gate that counts is the driver's, on the commit.
5. **Tests**: test behaviour, one test per behaviour. Extend an existing test with a new row
   (table-driven) instead of copying it; copied tests trip duplication gates.
6. **Boundaries**:
   - Stay inside the ticket's scope and its own worktree.
   - Commit locally. **Do not push, do not open a PR, do not post anywhere.** The driver does
     those.
   - Never touch the default branch, other branches, or data, databases and containers you did
     not create.
   - Stop only the processes you started, by PID. Never kill by name or pattern: other sessions
     run the same tools.
7. **Judgement calls**: when the ticket is unclear or contradicts the code, write the question
   and your assumption in the report, take the safest reading, and continue.
8. **Verification** (user-visible tickets only): the profile's verify method, the user to log in
   as, and the proof to capture (before and after screenshots of the changed screen, and one
   unchanged control screen). Write the proof files to `<worktree>/.proof/`.
9. **Report, once**: hand back one time, at the end, with the final report. A progress message
   ends the agent's run and its local processes. The report holds: the branch and the head SHA,
   what changed per file, the test commands and their real output lines, the standards skill
   call, the proof files, questions and assumptions, and anything skipped.

## Check the report, do not trust it

Read the diff, not the summary. Check that the commits exist on the branch, that the tests ran
(the real output lines), that the diff stays in scope, and that every proof file exists. A
report without a commit is a failed attempt.
