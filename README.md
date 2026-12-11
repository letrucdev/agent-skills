# Agent skills

Skills for coding agents (Claude Code, Codex, Cursor and the other agents the `skills` CLI supports).

| Skill | What it does |
|---|---|
| [`research-first-workflow`](skills/research-first-workflow/SKILL.md) | Branch per change; read the official docs of the versions in use and well-maintained open-source projects first; write an assessment before editing; Clean Code, Clean Architecture, DDD and SOLID inside the project's structure; user-facing strings in constants files; reusable functions instead of repeats; merge after review and passing tests. |

## Install

```bash
npx skills add https://github.com/letrucdev/agent-skills --skill research-first-workflow
```

Useful options of the [`skills` CLI](https://github.com/vercel-labs/skills):

- `-a claude-code -a codex` to choose the agents to install for, `-g` to install for your user instead of the
  project, `--copy` to copy the files instead of linking them, `-y` to skip the prompts.
- `npx skills add https://github.com/letrucdev/agent-skills --list` lists the skills in this repository.
- `npx skills update` brings installed skills up to date with this repository.

## Using it in a project

The skill defers to the project's own instruction files (`CLAUDE.md`, `AGENTS.md`, conventions docs). Put the
project-specific answers there: branch naming, test commands, the layers that exist, where the constants files
live. A line in `CLAUDE.md` or `AGENTS.md` such as

> Every feature, fix or refactor follows the `research-first-workflow` skill.

makes the agent use it for every change.
