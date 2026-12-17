# Agent skills

Skills for coding agents (Claude Code, Codex, Cursor and the other agents the `skills` CLI supports).

| Skill | What it does |
|---|---|
| [`research-first-workflow`](skills/research-first-workflow/SKILL.md) | Interview the user first (`grill-me`) until the requirements are clear; search unclear terms and principles (SOLID, DDD, …) at their source before using them, then confirm them with the user; branch per change; read the official docs of the versions in use and well-maintained open-source projects first; search outside before deciding whether a library or platform API already does the job, and never hand-roll technical concerns (dates and time zones, money, input formats, crypto…); look up agent skills with `find-skills` for every library in use and every deep technical area (database, security, performance, infrastructure…), since this skill covers only workflow and code style, and ask before using one, or ask what to do when none exists; use the library's MCP server and its own CLI commands (create, generate, migrate, update, remove) instead of copying templates or hand-writing what they produce; for authentication and authorization, ask which method (session, JWT, OAuth 2.0 / OIDC, Auth0 or another provider, …), which model (by role, by permission, by policy, by ownership, …) and which compliance standard (PCI DSS, ISO/IEC 27001, OWASP ASVS, …) applies, citing the standard behind each (OIDC, RFC, NIST, OWASP) at its latest version, checked at the source each time and followed in the code, then implement them with a library that supports them, guided by that library's agent skill (vendor skills such as `auth0/agent-skills`, `better-auth/skills`, `clerk/skills` first), instead of hand-written code; for relational databases, ask whether names are `snake_case` or `PascalCase` and how date-times are stored, keep schemas in 3NF (denormalize only with a written reason), English enum codes in compared columns, defaults such as `now()` in the database, pagination, sorting, search and filtering in the backend and the database (elsewhere only with your approval and a reason), and no SQL injection, N+1 queries, redundant indexes or oversized columns; write an assessment before editing; Clean Code, Clean Architecture, DDD and SOLID inside the project's structure; user-facing strings in constants files; named constants and enums instead of magic numbers and strings; the project's linter and formatter (ESLint, Prettier, …) run after coding, with one config shared by every editor and IDE, and the language's or framework's standard tool proposed, after asking, when there is none; comments only for the why; reply in the user's language, English for agents, documents and examples; reusable functions instead of repeats; merge after review and passing tests. |
| [`grill-me`](skills/grill-me/SKILL.md) | Interviews you before any work: unpacks the request into goal, parts, terms and assumptions; raises anything odd, contradictory, risky or unreasonable first, with a fitting alternative; adds ideas you did not mention (edge cases, simpler or proven options) as questions; asks each decision as a choice (options, the recommended one first, or type your own) through `AskUserQuestion` / `request_user_input` when the agent has one; works only after you confirm the final decision list. Used automatically, or `/grill-me`. |
| [`native-ui-design`](skills/native-ui-design/SKILL.md) | Studies 3 to 5 leading products of the same category first (their structure and their visual personality: colour, imagery, type, warmth), then designs or restyles UI in the platform's own design language by default (Fluent 2 / WinUI 3 on Windows, Apple HIG with Liquid Glass on macOS and iOS, Material 3 on Android, GNOME or KDE HIG on Linux; for the web and cross-platform frameworks, the project's design system or the target OS), after asking you which style you want unless the project's design system or your description already settles it; reads the official guidelines first and looks up platform design skills (Microsoft's WinUI plugin, HIG and Material skills), asking before installing one; asks for the brand colour and the motion level too; picks UI and animation libraries platform-first (the project's, then the platform's own kit and motion APIs, then maintained libraries such as shadcn/ui, Motion or GSAP), decorative motion only when you approve it and always behind the reduce-motion setting; uses the platform's own fonts, colours and materials, icons from the project's set, then the platform's (SF Symbols, Segoe Fluent Icons, Material Symbols, …), then a maintained library; no emoji anywhere unless asked; checks the screens against 21 rules against the AI-generated look, with screenshots in light and dark mode and, for the web, `npx impeccable detect`. |
| [`research-first-review`](skills/research-first-review/SKILL.md) | Run on request (`/research-first-review [git ref \| path \| all]` in Claude Code, `$research-first-review` in Codex): reviews the current changes or existing code against `research-first-workflow`, the project's conventions and its business documents, including how authentication and authorization are implemented and how relational databases are designed and queried; lists each non-compliance as a bullet with the fix, and reports deviations backed by a written decision as intentional. |

## Install

```bash
npx skills add https://github.com/letrucdev/agent-skills --skill research-first-workflow grill-me research-first-review native-ui-design
# glossary and ADRs during the interview
npx skills add https://github.com/mattpocock/skills --skill domain-modeling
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

## Agents

The skills follow the open [Agent Skills specification](https://agentskills.io/specification): a `SKILL.md` with
`name` and `description`, plus `references/` loaded when a step needs them. They work in any client of the standard;
the `skills` CLI installs them where each agent looks ([full list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)):

| Agent | `-a` value | Project folder | Workflow | Review |
|---|---|---|---|---|
| Claude Code | `claude-code` | `.claude/skills/` | used automatically, or `/research-first-workflow` | `/research-first-review [ref \| path \| all]` |
| Codex | `codex` | `.agents/skills/` | used automatically, or `$research-first-workflow` | `$research-first-review` with the scope in words, or pick it in `/skills` |
| Cursor | `cursor` | `.agents/skills/` | used automatically | ask for it by name, with the scope |
| Gemini CLI | `gemini-cli` | `.agents/skills/` | used automatically | ask for it by name, with the scope |
| GitHub Copilot | `github-copilot` | `.agents/skills/` | used automatically | ask for it by name, with the scope |
| OpenCode | `opencode` | `.agents/skills/` | used automatically | ask for it by name, with the scope |

- The review runs only when asked: `disable-model-invocation` does this in Claude Code, and its
  `agents/openai.yaml` (`allow_implicit_invocation: false`) does it in Codex. Other agents ignore both, so they may
  also pick it on their own when a request matches its description.
- Where an agent cannot invoke one skill from another, the skills fall back to reading the other skill's `SKILL.md`.
  Where it has no web search, they ask you for the documents or URLs.
- The skills were benchmarked only with Claude Code; behaviour in
  other agents is expected from the specification, not measured.

## Using it in a project

The skill defers to the project's own instruction files (`CLAUDE.md`, `AGENTS.md`, conventions docs). Put the
project-specific answers there: branch naming, test commands, the layers that exist, where the constants files
live. A line in `CLAUDE.md` or `AGENTS.md` such as

> Every feature, fix or refactor follows the `research-first-workflow` skill.

makes the agent use it for every change.

To check compliance, run the review with a scope: nothing (current branch and uncommitted changes), a git ref such
as `main` (changes since it), or a path such as `src/orders` or `all` (existing code). In Claude Code that is
`/research-first-review main`; in Codex, `$research-first-review on main`. A deviation counts as intentional only when it is written down with
its reason in an ADR, a decisions file, the instruction files, a commit message or a code comment; everything else
is listed as must fix.
