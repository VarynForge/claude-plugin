# VarynForge plugin for Claude

VarynForge builds and runs shorts channels. The work is done by your own agents: this plugin turns a Claude Code or Codex session into a worker that waits for jobs from the VarynForge app and does them on your computer.

The product is still being built. You can register a worker today; the app does not have a screen for creating jobs yet.

## Install

In Claude Code:

```
/plugin marketplace add VarynForge/claude-plugin
/plugin install varynforge@varynforge
```

In Codex:

```
codex plugin marketplace add VarynForge/claude-plugin
codex plugin add varynforge@varynforge
codex mcp login varynforge
```

## What's inside

| Skill | What it does |
| --- | --- |
| `worker` | Registers the session with VarynForge, waits for jobs, does them on your computer and hands back the results. Needs a VarynForge account. |
| `connect` | Asks the VarynForge MCP server what it offers today, and follows its setup guide. |

The plugin also registers the `varynforge` MCP server (`app.varynforge.com`), which both skills use.

## If you used the SEO skills

VarynForge closed its SEO product in December 2026. Version 2.0.0 removes the `draft-check`, `keyword-research` and `interlink-audit` skills, which were built for it. They are still in this repo's history. To remove the plugin:

```
/plugin uninstall varynforge@varynforge
```

## Disclosures

- The bundled MCP server URL carries `?via=plugin`, a static marker that lets us tell plugin installs apart from other connections.
- When your agent host first uses the server it performs an anonymous handshake to list the available tools. That request appears in our server logs like any other.
- The `worker` skill checks in with VarynForge every 5 minutes for as long as you leave it running, which uses your agent's plan. It uploads the files a job asks for, and anyone who has a file's address can open it. The keys a job needs are read from your computer's environment and are never sent to us.

## Issues

Open one here for anything that is wrong or missing.
