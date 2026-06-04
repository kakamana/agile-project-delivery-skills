# Using these skills across tools

The skills are plain Markdown, so any agent that reads instruction files can use them.

## Claude Code
Copy `skills/*` into `~/.claude/skills/` (global) or `.claude/skills/` (per project).

## Cursor
Paste a skill body into `.cursor/rules/<skill>.mdc`.

## Codex CLI
Append skill bodies to your project `AGENTS.md`.

## Gemini CLI
Add skill bodies to `GEMINI.md`.

## Suggested sequence
Run them in delivery order: feasibility -> BRS/FRS -> user stories -> test cases ->
test plan/traceability -> automation -> backlog/epics -> project & sprint plan ->
risk register -> release & closure.
