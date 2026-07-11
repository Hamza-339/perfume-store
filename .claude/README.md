# .claude/ — Claude Code configuration for this project

This folder tells Claude Code how to work on the perfume store. It is
committed to git so anyone who clones the repo gets the same setup.

## Folders

- `agents/` — Subagents. Each is a `<name>.md` file with YAML frontmatter
  (name, description, tools, model) and a system prompt. Each subagent runs
  in its OWN context window and returns only a summary, which keeps the main
  conversation clean. Create them with the `/agents` command in Claude Code.
  Planned agents: backend-engineer, frontend-engineer, code-reviewer, tester.

- `skills/` — Skills. Each skill is a folder containing a `SKILL.md` file
  (YAML frontmatter + markdown instructions). Skills teach Claude HOW to do
  a repeatable task (e.g. "how we build an API endpoint"). Claude loads a
  skill only when your prompt matches its description (progressive disclosure),
  so many skills cost almost no context until used.
  Planned skills: mern-api-endpoint, react-component, coding-standards.

- `rules/` — Optional `.md` files with subsystem-specific instructions
  (e.g. rules that only apply inside `server/`). Keeps CLAUDE.md itself short.

- `settings.json` — Permissions and hooks. Manage interactively with the
  `/permissions` command rather than hand-editing when possible.

## Rule of thumb
- Skill  = "how to do something" (procedural knowledge).
- MCP    = "access to something" (GitHub, MongoDB, browser).
- Subagent = "do this heavy/noisy task in an isolated context".
- CLAUDE.md = the always-loaded project memory. Keep it lean.
