# The repo profile

The method of this skill is constant. The facts of each repo are not. The profile holds those
facts, so the second run in a repo starts from them instead of discovering them again. Every
agent brief, every permission question and every monitor pass reads the profile.

## Where it lives

Look in both places before you conclude there is no profile:

1. `.claude/workstream.md` at the repo root. Use this when the team may see it.
2. `~/.claude/workstream-profiles/<repo-dir-name>.md`. Use this for a repo you do not own, or
   when the user does not want the file in the repo.

A workstream that spans several repos has one profile per repo. The handoff names each one.

## Build it by reading, not by trying

Read in this order and stop at the first source that answers a field: `CLAUDE.md` / `AGENTS.md`
and project skills; the CI config (`.github/workflows/*`, `.gitlab-ci.yml`, others); the
manifests (`package.json`, `pyproject.toml`, `Makefile`, `justfile`, `docker-compose.yml`); the
pre-push hooks; the README; the user's memory files. Ask the user only for a field no file
answers, and ask for all such fields in the first question of the run.

A command in the profile is the command CI runs, not the command you guess. A lint that passes
with the wrong config fails in CI.

## Fields

| Field | What it answers |
|---|---|
| **forge** | GitHub, GitLab or other. Host. The CLI (`gh`, `glab`). Project path. See `adapters.md`. |
| **base** | The default branch, read from `git symbolic-ref refs/remotes/origin/HEAD`, or when that is not set, `gh repo view --json defaultBranchRef` / `git remote show origin` ("HEAD branch"). Never assume `main`. |
| **tracker** | Where tickets live: Jira, Linear, Trello, GitHub issues, GitLab issues, or the local file tracker. The status names for "in progress", "in review" and "done" (on GitHub and GitLab issues, the labels). How to list free tickets, claim one, link a PR, set an estimate, and write a dependency. How a ticket finished with nothing to merge is closed. Required fields on create (labels, points). When `adapters.md` has no column for the tracker, a command for every row of its tracker table. |
| **commands** | Install, unit tests, lint, format, typecheck: each one exactly as CI runs it, plus how to run one test file. |
| **ci** | The blocking jobs. Known flaky jobs and time windows. Typical queue time. How to retry one job. How to skip CI on a push that carries no work, and how to start a check run on a head that has none. The **mode** and, in `batch` mode, the **batch close** command (see below). |
| **review** | PR title format, description template and where it is, required approvals, merge method (squash or merge), and who may merge. The **open PR**, **before push** and **merge rule** fields (see below). The **merge fallback**: what merges a PR the rule allows when the usual merge or the batch close refuses it (for example a plain pinned merge for a set the batch close cannot end with). |
| **verify** | How a user-visible change is proven: the skill or command (for example `verify-in-browser`), the environment, the test user, and what the proof must contain in the PR. |
| **specialists** | The subagent types and the standards skills this project has (developer, test, review). The driver names them in every brief. When there are none, `general-purpose` plus the standards files. |
| **worktree** | The steps a fresh worktree needs before tests run: submodules (at the pinned commit), env files, dependency install, generated code. What must never be shared between worktrees. |
| **slots** | What each parallel slot needs for itself: ports, a database name, a browser profile. Default concurrency cap. **Gates at once**: how many gates may run on this machine at the same time, across every session. **Gate count**: a command that prints how many gates run on the machine now, read from the machine (the databases or containers gates bring up), leaving out orphans; or a lock or slot script that waits for a free slot. |
| **paired repos** | Other repos that change together (translations, contracts, a shared library), and the merge order between them. |
| **artefacts** | Environment failures in this repo that look like bugs, one line each, with the fix. |

## Method fields

Most fields are facts the method uses. These four change the method itself. Each has a default
that is this skill's own text; set one only when a repo file says so, and cite that file next to
it. A set field wins over the skill, even when it is less strict.

| Field | Default | Other value |
|---|---|---|
| **ci mode** | `per-pr`: every PR runs its own checks; the run catches each branch up when the base advances. | `batch`: checks cost real money or a scarce budget, and drafts run none. The PRs of a wave stay drafts, are caught up once, and are checked once together by the **batch close** command, which also merges them (`drive.md` step 6). |
| **open PR** | `after report`: the driver opens the draft PR when the agent reports. | `at claim: <command>`: the repo wants the PR to exist before any work (for example to take its number). The driver runs the command right after the claim. |
| **before push** | none | Steps the repo requires before any push, such as a review and its receipt that a pre-push hook checks. |
| **merge rule** | The human-approval rule in `permissions.md`. | The repo's own rule, for example merge groups by kind of change in a repo with no human review. It replaces the approval part only: green checks on the merged head, no open human thread and the proof still hold. |

## Template

```markdown
# workstream profile: <repo>

## forge
- GitLab at <host>, CLI `glab`, project `<group/repo>`; base `<branch>`

## tracker
- <Jira project KEY | Linear team | Trello board | GitHub issues | file tracker at <path>>
- statuses: in progress = "<name>", in review = "<name>", done = "<name>" (labels on GitHub/GitLab issues)
- list free: `<cmd>`; claim: `<cmd>`; link a PR: `<cmd>`; estimate: `<field>`; dependencies: <how written>
- close with no PR: `<command, with the reason as its comment>`
- on create: <labels, points field, components>

## commands (as CI runs them)
- install: `<cmd>`
- unit: `<cmd>`; one file: `<cmd> <path>`
- lint: `<cmd>`; format check: `<cmd>`; typecheck: `<cmd>`

## ci
- blocking: <jobs>; allowed to fail: <jobs>
- flaky: <job> during <window>; retry with `<cmd>`
- skip CI, only on a push with no work: `<option>`; start a run on a head with none: `<cmd>`
- mode: <per-pr | batch>; batch close: `<command>` (batch only)

## review
- title: `<format>`; description template: `<path>`
- approvals: <n> from <whom>; merge: <squash | merge>; merges by: <user | agent with rules>
- open PR: <after report | at claim: `<command>`>
- before push: <none | steps>
- merge rule: <default | the repo's rule, with its source>
- merge fallback: <none | `<command>` for <which PRs>>

## verify
- user-visible changes: `<skill or command>` against <env>, user <who>
- proof in the PR: <screenshots inline | video link | report>

## specialists
- implement: `<subagent type>` (backend), `<subagent type>` (frontend); standards skill `<name>`
- test: `<type>`; review: `<type>`

## worktree
- after `git worktree add`: <steps>
- never share: <node_modules | .venv | db>

## slots
- cap <n>; slot k uses ports <base + 10k>, db `<name>_k`
- gates at once: <n> per machine; gate count: `<command>`

## paired repos
- <repo>: merge first, then re-pin in <repo>

## artefacts
- <symptom> → <cause> → <fix>
```

Add one line to **artefacts** or **ci** every time a run meets a surprise. That line is the
cheapest lesson the next run gets.
