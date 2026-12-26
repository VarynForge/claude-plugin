# VarynForge plugin for Claude

VarynForge closed its SEO product in December 2026. Version 2.0.0 removes the `draft-check`, `keyword-research` and `interlink-audit` skills, which were built for it. Their last version is in this repo's history, at release 1.0.0.

What is left is the connection to the VarynForge MCP server (`app.varynforge.com`) and the `connect` skill, which asks the server what it offers today. New tools will appear on the server when they are ready.

## Uninstall

```
/plugin uninstall varynforge@varynforge
```

## Install

```
/plugin marketplace add VarynForge/claude-plugin
/plugin install varynforge@varynforge
```

## Disclosures

- The bundled MCP server URL carries `?via=plugin`, a static marker that lets us tell plugin installs apart from other connections.
- When your agent host first uses the server it performs an anonymous handshake to list the available tools. That request appears in our server logs like any other.

## Issues

Open one here for anything that is wrong or missing.
