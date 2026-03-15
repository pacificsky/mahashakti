# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

Mahashakti is a Claude Code plugin (forked from [obra/superpowers](https://github.com/obra/superpowers)) that provides a complete software development workflow via composable "skills". It ships as a multi-platform plugin supporting Claude Code, Cursor, Codex, OpenCode, and Gemini CLI.

## Repository Layout

```
.claude-plugin/     # Claude Code plugin manifest (plugin.json, marketplace.json)
.cursor-plugin/     # Cursor plugin manifest
.codex/             # Codex install instructions
.opencode/          # OpenCode install instructions
skills/             # Core skill definitions (each skill = directory with SKILL.md)
agents/             # Agent definitions (code-reviewer.md)
commands/           # Slash commands (brainstorm, execute-plan, write-plan) — all deprecated
hooks/              # SessionStart hook: injects using-superpowers skill into every session
  hooks.json        # Hook registration
  run-hook.cmd      # Cross-platform polyglot (bash + cmd.exe) hook runner
  session-start     # Bash script that reads SKILL.md and outputs JSON context injection
tests/              # Integration tests (run real Claude Code sessions in headless mode)
docs/               # Design specs, implementation plans, testing docs
```

## How the Plugin System Works

1. **Entry point:** `.claude-plugin/plugin.json` declares the plugin name, version, and metadata. `.cursor-plugin/plugin.json` adds explicit paths (`skills`, `agents`, `commands`, `hooks`).

2. **SessionStart hook:** On every session start/resume/clear/compact, `hooks/session-start` reads `skills/using-superpowers/SKILL.md`, escapes it for JSON, and injects it as `additionalContext`. This is the bootstrap — it tells Claude to check for and invoke skills before any action.

3. **Skills are loaded on-demand** via the `Skill` tool, not pre-loaded. Only `using-superpowers` is injected at session start. Each skill lives in `skills/<name>/SKILL.md` with YAML frontmatter (`name`, `description`).

4. **Platform adaptation:** Claude Code uses `hookSpecificOutput.additionalContext`; Cursor uses `additional_context`. The session-start script detects the platform via `CLAUDE_PLUGIN_ROOT` env var and emits the correct JSON shape.

## Skills Architecture

Skills follow a strict structure:

- **SKILL.md** — required, with YAML frontmatter containing only `name` and `description` (max 1024 chars total)
- **description** must start with "Use when..." and describe only triggering conditions, never workflow summary (to prevent Claude from shortcutting the full skill content)
- Supporting files are co-located in the skill directory for heavy reference or reusable prompts

The intended workflow chain: `brainstorming` → `using-git-worktrees` → `writing-plans` → `subagent-driven-development`/`executing-plans` (with `test-driven-development`) → `requesting-code-review` → `finishing-a-development-branch`

## Running Tests

Integration tests execute real Claude Code headless sessions and verify behavior by parsing `.jsonl` session transcripts.

```bash
# Run from the plugin root directory (required — skills only load from here)
cd /path/to/mahashakti

# Run integration tests
tests/claude-code/test-subagent-driven-development-integration.sh
tests/claude-code/test-subagent-driven-development.sh
tests/claude-code/test-document-review-system.sh

# Analyze token usage from a session
python3 tests/claude-code/analyze-token-usage.py ~/.claude/projects/<project-dir>/<session-id>.jsonl
```

**Requirements:**
- `claude` CLI must be installed and available
- Plugin must be enabled in `~/.claude/settings.json` (`"superpowers@superpowers-dev": true` in `enabledPlugins`)
- Tests use `--permission-mode bypassPermissions` and `--add-dir` for temp directories
- Tests take 10-30 minutes (real subagent sessions)

## Writing Skills

Skills follow TDD: write pressure-test scenarios first (RED), write the skill (GREEN), close loopholes (REFACTOR). See `skills/writing-skills/SKILL.md` for the full methodology.

Key conventions:
- Skill names use lowercase-with-hyphens, verb-first gerunds preferred (`brainstorming`, not `brainstorm-skill`)
- Flowcharts use graphviz `dot` syntax, only for non-obvious decision points
- Cross-reference other skills by name with `superpowers:skill-name`, never with `@` file paths (which force-load and burn context)
- Token efficiency matters: getting-started skills < 150 words, frequently-loaded < 200, others < 500

## Version Management

Version is tracked in three places that must stay in sync:
- `.claude-plugin/plugin.json` → `version`
- `.claude-plugin/marketplace.json` → `plugins[0].version`
- `.cursor-plugin/plugin.json` → `version`
