# Adapters: forge and tracker

The method speaks of a **PR** (a pull request or a merge request), a **check run** (a pipeline,
a workflow run) and a **ticket** (an issue in any tracker). This file maps each action to the
tool of the forge and the tracker in the profile. When the project uses another tool, find its
equivalent once and add it to the profile.

Detect the forge from `git remote get-url origin`: `github.com` or a GitHub Enterprise host
means `gh`; a GitLab host means `glab`. On a self-managed host, run the CLI inside the checkout
so it picks the right host.

## Forge

| Action | GitHub (`gh`) | GitLab (`glab`) |
|---|---|---|
| Create a draft PR | `gh pr create --draft --base <base> --title … --body-file …` | `glab mr create --draft --target-branch <base> --title … --description …` |
| PR state, head SHA, conflicts | `gh pr view N --json state,isDraft,mergeable,headRefOid,reviewDecision` | `glab api projects/:id/merge_requests/N` (`state`, `sha`, `has_conflicts`, `detailed_merge_status`) |
| Checks of the head SHA | `gh pr checks N` or `gh api repos/:o/:r/commits/<sha>/check-runs` | `glab api "projects/:id/pipelines?sha=<sha>"`, then `/pipelines/<id>/jobs` (`allow_failure`) |
| Failed log | `gh run view <run> --log-failed` | `glab api projects/:id/jobs/<job>/trace` |
| Retry one job | `gh run rerun <run> --failed` | `glab ci retry <job>` |
| Review threads | GraphQL `pullRequest.reviewThreads` (`isResolved`, comments) plus `gh api repos/:o/:r/issues/N/comments` | `glab api "projects/:id/merge_requests/N/discussions?per_page=100&page=<p>"`: read every page |
| Reply in a thread | `gh api repos/:o/:r/pulls/N/comments/<id>/replies -f body=…` | `glab api -X POST projects/:id/merge_requests/N/discussions/<d>/notes -f body=…` |
| Resolve a thread | GraphQL `resolveReviewThread` | `glab api -X PUT projects/:id/merge_requests/N/discussions/<d> -f resolved=true` |
| Approvals | `reviewDecision`, `gh api repos/:o/:r/pulls/N/reviews` | `glab api projects/:id/merge_requests/N/approvals` |
| Mark ready | `gh pr ready N` | `glab mr update N --ready` |
| Merge, pinned to the SHA you checked, with the profile's merge method | `gh pr merge N --squash` (or `--merge`) `--match-head-commit <sha>` | `glab api -X PUT projects/:id/merge_requests/N/merge -f sha=<sha> -f squash=<true or false>` |
| Skip CI on a push that carries no work | `[skip ci]` in the commit message | `git push -o ci.skip` |
| Start checks on a head that has none | `gh workflow run <workflow> --ref <branch>` when it has `workflow_dispatch`, else push an empty commit without the skip | `glab ci run --branch <branch>` |
| Upload an image for the PR body | commit it to the branch, or attach in the web UI | `curl --form file=@… <host>/api/v4/projects/:id/uploads` with the token, then embed the relative markdown |

Gotchas that cost runs before:

- Discussion and comment lists paginate. Read every page before you say "no open threads".
- A reply to a plain (non-thread) comment can open a new resolvable thread. Resolve it too.
- After a push, wait until the PR shows the new head SHA before you read its checks. Else you
  read the checks of the old commit.
- Merge with the SHA you verified. A merge without the pin can merge a commit nobody checked.

## Tracker

| Action | Jira | Linear | Trello | GitHub issues | GitLab issues | File tracker |
|---|---|---|---|---|---|---|
| Read a ticket | Atlassian MCP `jira_get_issue` or `acli` | Linear MCP | REST `GET /1/cards/<id>`, or the repo's wrapper | `gh issue view N` | `glab issue view N` | read the file |
| Free tickets | JQL on status and no assignee | unassigned issues in the start state | cards in the start list with no member | open, no assignee, no in-progress label | same as GitHub | `status: ready` |
| Children of the workstream | JQL `parent = KEY` | sub-issues | the parent card's checklist, or a label | sub-issues, or the task list in the parent | child items of the epic, or linked issues | files in `tickets/` |
| Dependencies | issue links of type `Blocks` | `blocks` relations | "Blocked by <card link>" lines (no native link) | "Blocked by #N" lines | `blocks` links | `blocked_by:` in frontmatter |
| Claim | assign, then the in-progress transition | assign, then the started state | add the member, then move to the in-progress list | `gh issue edit N --add-assignee @me` and the in-progress label | `glab issue update N --assignee` and the label | `status: in-progress` |
| Move status | transitions (list them first) | state update | move to the status's list | labels, or close for done | labels, or close for done | `status:` in frontmatter |
| Link a PR | the key in the branch or PR title (dev panel), or a remote link | the key in the branch (integration), or an attachment | attach the PR URL | `#N` in the PR body | `#N` in the MR description | `pr:` in frontmatter |
| Estimate | the points field | the estimate field | the profile's custom field or label | a label or a project field | `/estimate`, or weight | `estimate:` in frontmatter |
| Comment | add comment | add comment | `POST /1/cards/<id>/actions/comments` | `gh issue comment` | `glab issue note` | append to `## Log` |
| Close with no PR | comment the reason, then the done transition | comment, then the done state | comment the reason, then move to the done list | `gh issue close N --comment "<reason>"` | `glab issue note` with the reason, then `glab issue close N` | `status: done` and the reason in `## Log` |

A repo wrapper for the tracker (a script the profile names) wins over this table. `Closes #N` in a
PR body closes the issue on merge: use it only when that is the run's done move.

Read every tracker write back. Tools can drop a comment that rides on a transition, and can
mangle brackets, braces and keys in the text.

### The file tracker

Use it when the project has no tracker, or the user does not want tickets in it. It lives at
`~/.claude/workstreams/<slug>/`:

```
workstream.md          # goal, decisions, shared conventions, ticket map, out of scope
tickets/<KEY>.md       # one per ticket; frontmatter: key, title, status, blocked_by, area, pr
log.md                 # one line per event the driver records
```

Keys are `<SLUG>-1`, `<SLUG>-2`, and so on. Branch names and PR titles use them like tracker
keys, so every later search by key still works.
