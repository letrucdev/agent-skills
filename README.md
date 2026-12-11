# Agent skills

Skills for coding agents (Claude Code, Codex, Cursor and the other agents the `skills` CLI supports).

| Skill | What it does |
|---|---|
| [`research-first-workflow`](skills/research-first-workflow/SKILL.md) | Interview the user first (`grilling` from mattpocock/skills) until the requirements are clear; search unclear terms and principles (SOLID, DDD, …) at their source before using them, then confirm them with the user; branch per change; read the official docs of the versions in use and well-maintained open-source projects first; search outside before deciding whether a library or platform API already does the job, and never hand-roll technical concerns (dates and time zones, money, input formats, crypto…); look up agent skills for every library in use with `find-skills` and ask before using one, or ask what to do when none exists; use the library's MCP server and its own CLI commands (create, generate, migrate, update, remove) instead of copying templates or hand-writing what they produce; write an assessment before editing; Clean Code, Clean Architecture, DDD and SOLID inside the project's structure; user-facing strings in constants files; named constants and enums instead of magic numbers and strings; comments only for the why; reply in the user's language, English for agents, documents and examples; reusable functions instead of repeats; merge after review and passing tests. |
| [`research-first-review`](skills/research-first-review/SKILL.md) | Slash command `/research-first-review [git ref \| path \| all]`: reviews the current changes or existing code against `research-first-workflow`, the project's conventions and its business documents; lists each non-compliance as a bullet with the fix, and reports deviations backed by a written decision as intentional. |

## Install

```bash
npx skills add https://github.com/letrucdev/agent-skills --skill research-first-workflow research-first-review
# the interview step uses these two skills from mattpocock/skills
npx skills add https://github.com/mattpocock/skills --skill grilling domain-modeling
# looking up agent skills for the libraries in use
npx skills add https://github.com/vercel-labs/skills --skill find-skills
```

Claude Code users who already have the `mattpocock-skills` plugin (`claude plugin install
mattpocock-skills@claude-plugins-official`) can skip the mattpocock command.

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

To check compliance, type `/research-first-review` (current branch and uncommitted changes),
`/research-first-review main` (changes since a ref), or `/research-first-review src/orders` or
`/research-first-review all` (existing code). A deviation counts as intentional only when it is written down with
its reason in an ADR, a decisions file, the instruction files, a commit message or a code comment; everything else
is listed as must fix.
