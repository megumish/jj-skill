# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an [Agent Skill](https://agentskills.io) for [jujutsu (jj)](https://docs.jj-vcs.dev/) version control. It teaches AI coding agents to use jj instead of git. The skill follows the Agent Skills open standard and can be installed in Claude Code, Cursor, Gemini CLI, GitHub Copilot, and Windsurf.

## Version Control

This repository uses **jj (jujutsu)**, not git. Never use raw git commands — use the `/jj` skill for all version control operations. Minimum supported jj version: **0.41.0** (see `.min-jj-version`).

## Repository Structure

```
skills/jj/
├── SKILL.md                        # Main skill definition (frontmatter + instructions)
└── references/
    └── command-reference.md        # Full jj command reference
```

- `SKILL.md` — Contains YAML frontmatter (name, description, trigger conditions) followed by the skill content: git-to-jj mapping, core workflows, push operations, and troubleshooting
- `references/command-reference.md` — Detailed command reference covering workspaces, bookmarks, conflict resolution, undo/recovery, and advanced operations
- `.min-jj-version` — Single-line file specifying the minimum jj version this skill supports

## Development Notes

- There is no build system, linter, or test suite — the project consists entirely of Markdown documentation files
- When editing skill content, preserve the YAML frontmatter format in `SKILL.md` (the `---` delimited block at the top)
- The `description` field in SKILL.md frontmatter determines when AI agents activate this skill — keep it accurate and comprehensive
