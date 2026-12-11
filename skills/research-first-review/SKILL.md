---
name: research-first-review
description: Review the current changes or existing code of a project against the research-first-workflow skill, the project's own conventions and its business documents, and list every non-compliance as a bullet to fix. Deviations backed by a written decision are reported as intentional; anything else must be brought into line. Run it as a slash command.
disable-model-invocation: true
argument-hint: "[git ref | path | all]"
---

# Research-first review

A read-only review. It finds and explains problems; it does not edit code. Write the report in the user's language.

## 1. Pin the scope

Read the argument the user typed after the command:

- **Nothing**: the uncommitted changes plus the commits of the current branch since it left the default branch
  (`git diff $(git merge-base HEAD <default>)` and `git status`). On the default branch with a clean tree, ask
  whether to review the last commit or the whole project.
- **A git ref** (`main`, a SHA, `HEAD~3`): `git diff <ref>` (working tree included) and `git log <ref>..HEAD`.
- **A path, or `all`**: the existing code under that path, or the whole project (audit mode). In audit mode on a
  large project, review one feature or module per sub-agent in parallel.

Confirm the ref resolves and the scope is not empty before going further.

## 2. Gather the yardsticks

Read all of these before judging any line. Facts come from files, not from the user.

1. **Rules**: invoke the `research-first-workflow` skill and use its steps 0-6 as the checklist. If it is not
   installed, tell the user to install it (`npx skills add https://github.com/letrucdev/agent-skills --skill
   research-first-workflow`) and stop.
2. **The project's own conventions**: `CLAUDE.md`, `AGENTS.md`, `.cursor/rules`, `.github/copilot-instructions.md`,
   `CONTRIBUTING.md`, coding-standards and architecture docs they point to, lint and format config. Where they are
   more specific than the skill, they are the rule.
3. **Business sources**: specs, requirements, use cases, user stories, glossaries, feature docs and API contracts
   (`docs/`, `specs/`, design docs, issue or ticket references in commit messages), and the reference documents
   they cite. If none exist, say so in the report and review conventions only.
4. **Decision records**: ADRs, a decisions or deviations file, notes in the instruction files, commit messages and
   PR descriptions, and code comments that state a reason (`shortcut: …`, `// intentionally …`, a suppressed lint
   rule with a reason).

## 3. Review

Check every file in scope against:

- **Workflow** (skill steps 0, 1, 6): work done on its own branch when required; callers of a changed function
  updated; a test that fails without the change; docs, conventions and decision log updated when made stale.
- **Libraries** (steps 2, 3): library features used as documented for the version in the lock or build file; no
  re-implementation of what an installed library or the codebase already provides; no new dependency without a
  reason. When unsure, check the official docs of that version and cite the URL.
- **Technical concerns** (step 3): the concerns the workflow lists (dates and time zones, money, input formats,
  IDs, i18n, file formats, crypto, retries) are handled by an installed library feature, the platform's standard
  API or a maintained library. Search for the signs of hand-written code: regexes for date or number formats, `+`
  or `*` arithmetic on milliseconds or offsets, manual `padStart` formatting, home-made parsers. Each one is a
  must-fix, and its fix names the feature, API or library to use, with its documentation URL.
- **Searched, not assumed**: for every piece of hand-written code that could be a library's job, search the docs of
  the installed libraries, the platform docs and the package registry yourself before reporting it, and cite what
  you found. For every library or framework in use, check for a recorded agent-skill lookup (workflow step 3): a
  skill found and the user's decision, or none found and the user's decision. A missing lookup is a must-fix.
- **Library tooling** (step 3): files a library's CLI generates (project skeleton, config, components, modules,
  migrations, upgrade changes) match what its command produces. Code copied from a template or sample, or retyped
  where a generator, migration tool or codemod exists, is a must-fix; its fix names the command. Where the library
  offers an MCP server that is configured, the decision record shows it was used.
- **Structure** (step 5): the project's layers and dependency rule kept, business rules in the domain or
  application service of their feature, other features reached through their public service, names in the
  domain's language; layers sized to the project (no port or factory without a real boundary); SOLID; Clean Code.
  Also check:
  - input parsed once at the boundary into typed values, and not re-parsed in inner layers;
  - each rule validated in one place and in the documented order;
  - only matching errors mapped to business error codes;
  - no test-only code in production classes;
  - no dead code, unused constants or generator leftovers;
  - no build outputs or caches committed;
  - comments only for the why, kept short. A comment or doc block that restates what a self-explanatory name or
    small function already says, narrates steps, or keeps commented-out code is a must-fix: delete it, or rename
    the code so it reads without it;
  - documents, records, comments, commit messages and examples in English unless the user asked for another
    language.
- **Strings and reuse** (step 5): user-facing texts and repeated literals in the area's constants file, not inline,
  all in the language of the business documents (framework default messages included); logic repeated in two or
  more places merged into one function or component in the layer that owns it.
- **Magic numbers and enums** (step 5): search the code in scope for numeric and string literals in conditions,
  calculations, schemas, annotations and messages. Each value with a business or technical meaning that is not a
  named constant or enum member is a must-fix, and so is a message that repeats a limit instead of interpolating its
  constant. A closed set (status, error code, role, type) that is not an enum, a comparison with a literal instead of
  an enum member, and a `switch` repeated where behaviour belongs on the enum are also must-fix. Each fix names the
  constant or enum and the module that should own it.
- **Before-done checks** (step 6): runtime requirements (language version, extensions, database extensions and
  privileges) declared; defaults and fallbacks of the business documents followed literally; every input the
  documents provide honoured.
- **Business**: every rule, state, limit, permission and message in the business sources is implemented correctly
  in scope; nothing in scope contradicts them; nothing is built that they do not ask for. Quote the document line
  for each finding.

Then sort every non-compliance:

- **Intentional**: a decision record from 2.4 names this deviation and its reason. Report it with the record's
  location. If the reason no longer holds (the code changed, the record contradicts a newer one), say so.
- **Must fix**: no written record. A verbal intent, a guess or "it looks deliberate" does not count: the code must
  follow the skill and the project's rules, or the deviation must be recorded and approved by the user.

Before reporting, open the code again and confirm each finding; drop any you cannot point to a line for. Skip what
the project's tooling already enforces.

## 4. Report

Use this shape, headings translated into the user's language, and one bullet per finding:

```markdown
## Must fix: conventions
- `path/to/file.ext:42`: <what is wrong>. Rule: <skill step or project doc + rule>. Fix: <the change that follows
  the convention, naming the existing helper, constants file or layer to use>.

## Must fix: business
- `path/to/file.ext:88`: <behaviour> contradicts <doc path or URL>: "<quoted line>". Fix: <the correct behaviour>.

## Intentional deviations
- `path/to/file.ext:120`: <deviation>. Recorded in <file:line or commit>: <reason>. <Still valid / stale, why>.

## Questions for the user
- <Only when two documents contradict each other or a business rule is ambiguous; give a recommended answer.>

**Summary**: <n> must fix (conventions), <n> must fix (business), <n> intentional; worst issue: <one line>.
```

Leave out an empty section. End by offering to fix the must-fix items; fixes then follow the
`research-first-workflow` skill.
