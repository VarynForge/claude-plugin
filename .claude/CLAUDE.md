# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Public marketplace repo for the **VarynForge plugin for Claude**. It connects an agent to the hosted VarynForge MCP server and ships two skills:

- `varynforge:worker`: a session that registers with the app, waits for jobs and does them
- `varynforge:connect`: a pointer to the server's own guide

The three skills of the closed SEO product were removed in 2.0.0.

**This repo is public.** Every file, commit message, PR title and PR body is customer-facing. Write everything for a prospect reading it.

## Layout

```
.claude-plugin/plugin.json      # plugin manifest
.claude-plugin/marketplace.json # marketplace listing (source: "./": this repo is both marketplace and plugin)
.mcp.json                       # hosted VarynForge MCP server
skills/connect/SKILL.md
skills/worker/SKILL.md          # must work in Claude Code, the Claude app's Code tab and Codex
.github/workflows/validate.yml  # CI: markdown-only guard + claude plugin validate --strict
.claude/                        # repo-dev tooling, NOT part of the shipped plugin.
                                # A CLAUDE.md at the repo root fails plugin validation, so keep it here.
```

## Commands

- `claude plugin validate --strict .`: runs in CI and must pass before any merge

## Hard Rules

- **Markdown and JSON only.** No scripts, `bin/`, `hooks/`, `monitors/` or `agents/`, not even dev helpers.
- **`connect` is a pointer.** It calls the server's `get_instructions` tool and holds no copy of its content: the server can be corrected, a file on a user's disk cannot.
- **`worker` follows the server.** The tools, the 5-minute check-in and the 11-minute silence limit are the VarynForge app's; change them there first, then here. The user's agent uploads files itself, to an address the server signs for one file. Keys are named, never read out or sent.
- **Words not to use** in any user-visible string: "premium", "powered by AI", "unlimited", competitor names.

## Conventions

- Plain `git` for version control, `gh` for PRs.
- No emojis in commit messages, PR titles, or code comments.
