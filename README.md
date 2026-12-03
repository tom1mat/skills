# skills

My personal collection of [Claude Code](https://claude.com/claude-code) agent
skills. Each skill is a self-contained folder with a `SKILL.md` that teaches the
agent a repeatable process — invoked automatically by description, or by name
with `/<skill-name>`.

## Skills

| Skill | What it does |
|-------|--------------|
| [`brainstorm`](skills/brainstorm) | Open-ended conversation to work out what you want, and why, before anything is planned or built; plays it back in chunks, can open a browser tab with mockups, and ends with a menu of next steps. Adapted from [obra/superpowers](https://github.com/obra/superpowers)' brainstorming skill (MIT, see its `LICENSE`). |
| [`cerrar-sesion`](skills/cerrar-sesion) | Session close-out (in Spanish): checks every loose end of the conversation has a durable home — ticket, PR, decision, memory, handoff or another live session — gives a closable / not-yet verdict, and offers environment improvements traced to moments of friction. Fires when you say you're closing the session. |
| [`buy-the-best`](skills/buy-the-best) | Guided five-step process for choosing the best product to buy among competing brands, models, and prices — turns an open-ended "which X should I get?" into one defensible, sourced pick. |
| [`descargar-playlist`](skills/descargar-playlist) | Turn a tracklist (e.g. Spotify screenshots) into ALAC files: finds each track on YouTube by duration and Topic channel, downloads with yt-dlp into a playlist folder, verifies nothing went missing, and explains adding it to Apple Music or rekordbox. |
| [`product-advisor`](skills/product-advisor) | An experienced PM/UX advisor that orients from the project's own docs, researches comparable products, and always presents validated options — never deciding for you. |
| [`workstream`](skills/workstream) | Runs a multi-PR effort in any repo and tracker: turns an agreed plan into a parent plus self-contained tickets, then drives them with parallel agents in worktrees through PRs, checks, browser proof, review and merge. Asks every permission once at the start, then works alone; learns each repo's commands and CI once in a profile. GitHub or GitLab; Jira, Linear, GitHub/GitLab issues, or a local file tracker. |
| [`workstream-handoff`](skills/workstream-handoff) | Plans the next workstream batch for a fresh session: classifies open tickets as free / gated / out of scope with evidence, groups them into waves so no two agents change the same code area, and writes a handoff file plus a paste prompt that carries the permissions in your own words. |
| [`system-first-frontend`](skills/system-first-frontend) | Build or review UI inside an established design system — nine principles for keeping it coherent by reusing components and tokens rather than inventing per screen. The conform-and-extend counterpart to greenfield visual design. |

## Layout

```
skills/
  <skill-name>/
    SKILL.md        # frontmatter (name, description) + the skill body
    *.md            # optional disclosed reference files (loaded on demand)
README.md
install.sh          # symlinks every skill into ~/.claude/skills
```

One folder per skill. Project-agnostic skills only — anything welded to a
specific codebase stays in that repo's `.claude/skills/` instead.

## Install

Symlink every skill in this repo into your personal skills directory
(`~/.claude/skills`), so edits here are picked up live:

```sh
./install.sh
```

Or install a single skill manually:

```sh
ln -s "$(pwd)/skills/product-advisor" ~/.claude/skills/product-advisor
```

Skills are also available in any project by copying a folder into that repo's
`.claude/skills/`.

## Adding a skill

Create `skills/<name>/SKILL.md` with YAML frontmatter:

```markdown
---
name: <name>
description: <what it is + when the agent should fire it>
---

# <Title>

...the process...
```

Keep `description` to genuine trigger phrases (one per branch), push on-demand
reference into sibling `.md` files, and prune anything the agent would do by
default. See Anthropic's guidance on writing skills for the principles.

## Merging

An agent working in this repo may merge its own PRs without asking: nothing here deploys, and
both machines pick a change up with `git pull`. After merging, pull on every machine that
links these skills (this Mac and tom-server).
