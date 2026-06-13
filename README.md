# Soapbox Connector Builder

A skill and reference standard for building portable MCP connector plugins that work in both Claude Code and Soapbox managed agents.

## Usage

Add this repo to Claude Code to get the `/build` and `/audit` commands:

```bash
# In Claude Code
/build arcadia, https://arcadia-mcp-production.up.railway.app/mcp, api_key
```

Or reference the skill directly in any Claude Code session by installing this plugin.

## The Standard

Every Soapbox MCP connector follows this structure:
- `.mcp.json` — Claude Code auto-connection config
- `.claude-plugin/plugin.json` — Plugin identity
- `.claude-plugin/marketplace.json` — Marketplace listing
- `skills/{name}/SKILL.md` — Capability skill for agents
- `commands/*.md` — Slash commands for key operations
- `logo.svg` — Company favicon

See `skills/soapbox-connector-builder/SKILL.md` for full documentation.

## Examples

- [arcadia-mcp](https://github.com/soapboxbuild/arcadia-mcp) — Utility data via Arcadia Arc
- [nectar-mcp](https://github.com/soapboxbuild/nectar-mcp) — Bill parsing via Nectar Climate
- [energy-star-mcp](https://github.com/soapboxbuild/energy-star-mcp) — EPA ENERGY STAR Portfolio Manager
