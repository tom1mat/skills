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
| Skip CI on the first push | `[skip ci]` in the commit message | `git push -o ci.skip` |
| Upload an image for the PR body | commit it to the branch, or attach in the web UI | `curl --form file=@… <host>/api/v4/projects/:id/uploads` with the token, then embed the relative markdown |

Gotchas that cost runs before:

- Discussion and comment lists paginate. Read every page before you say "no open threads".
- A reply to a plain (non-thread) comment can open a new resolvable thread. Resolve it too.
- After a push, wait until the PR shows the new head SHA before you read its checks. Else you
  read the checks of the old commit.
- Merge with the SHA you verified. A merge without the pin can merge a commit nobody checked.

## Tracker

| Action | Jira | Linear | GitHub issues | GitLab issues | File tracker |
|---|---|---|---|---|---|
| Read a ticket | Atlassian MCP `jira_get_issue` or `acli` | Linear MCP | `gh issue view N` | `glab issue view N` | read the file |
| Children of the workstream | JQL `parent = KEY` | sub-issues | sub-issues, or the task list in the parent | child items of the epic, or linked issues | files in `tickets/` |
| Dependencies | issue links of type `Blocks` | `blocks` relations | "Blocked by #N" lines | `blocks` links | `blocked_by:` in frontmatter |
| Move status | transitions (list them first) | state update | labels or close | labels or close | `status:` in frontmatter |
| Comment | add comment | add comment | `gh issue comment` | `glab issue note` | append to `## Log` |
| Close with no PR | comment the reason, then the done transition | comment, then the done state | `gh issue close N --comment "<reason>"` | `glab issue note` with the reason, then `glab issue close N` | `status: done` and the reason in `## Log` |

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
