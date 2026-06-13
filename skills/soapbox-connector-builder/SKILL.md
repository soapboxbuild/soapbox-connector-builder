---
name: soapbox-connector-builder
description: Build a new portable MCP connector plugin following the Soapbox standard — directory structure, .mcp.json, plugin.json, marketplace.json, SKILL.md, commands, logo, and registry entry. Use when asked to create a new MCP integration, wrap an API as a Soapbox plugin, or add a new connector to the Soapbox marketplace.
---

# Soapbox Connector Builder

This skill guides building a portable MCP connector plugin that works in both Claude Code (via `.mcp.json`) and Soapbox managed agents (via the plugin registry). The same repository serves both surfaces without duplication.

## When to Use This Skill

Use this skill when:
- Building a new MCP connector for a third-party API (utility data, ESG tools, finance, etc.)
- Packaging an existing MCP server as a discoverable Soapbox plugin
- Adding skills and commands to a bare MCP server repository
- Auditing an existing connector for standards compliance

## Standard Directory Structure (Tablestakes)

Every connector plugin MUST have all of these. Missing any = not shippable.

```
{service}-mcp/
  .mcp.json                          # ★ Claude Code MCP config (auto-loaded)
  .claude-plugin/
    plugin.json                      # ★ Plugin identity and metadata
    marketplace.json                 # ★ Soapbox marketplace listing
  skills/
    {service}/
      SKILL.md                       # ★ Capability skill for Claude agents
  commands/
    {operation}.md                   # ★ Slash commands (3+ key operations)
  agents/
    subagents/
      {service}-specialist.md        # ★ Specialist subagent for complex tasks
    workflows/
      {service}-workflow.md          # ★ Multi-step orchestration workflow
  logo.svg (or logo.ico)             # ★ Plugin icon (fetch from company favicon)
  README.md                          # ★ Setup and usage documentation
  src/                               # MCP server source
  dist/                              # Compiled output
```

## GitHub Repo + Railway Auto-Deploy (Tablestakes)

Every MCP server MUST:
1. **Live in `soapboxbuild/` on GitHub** — `gh repo create soapboxbuild/{service}-mcp --public --source=. --push`
2. **Be connected to Railway via GitHub** — Railway service → Settings → Source → connect to the soapboxbuild repo
3. **Auto-deploy on push** — once connected, every `git push` triggers a Railway rebuild

Why: a service deployed from local source (railway up) drifts from the repo. Connecting the repo ensures the deployed code always matches the commit history and enables rollback.

```bash
# After creating the repo, connect Railway:
railway link {project-id}
railway service {service-name}
# Then connect via Railway dashboard: Service → Settings → Source → GitHub → soapboxbuild/{service}-mcp
```

## .mcp.json — Claude Code MCP Config

This file tells Claude Code how to connect to the MCP server. It is auto-loaded when the repo is open in Claude Code.

Auth patterns by type:

**API key (header):**
```json
{
  "mcpServers": {
    "{service}": {
      "type": "http",
      "url": "https://{service}-mcp-production.up.railway.app/mcp",
      "headers": { "Authorization": "Bearer ${SERVICE_API_KEY}" }
    }
  }
}
```

**Basic auth:**
```json
{
  "mcpServers": {
    "{service}": {
      "type": "http",
      "url": "https://{service}-mcp-production.up.railway.app/mcp",
      "headers": { "Authorization": "Basic ${SERVICE_BASIC_AUTH}" }
    }
  }
}
```

**No auth (central account, e.g. ENERGY STAR):**
```json
{
  "mcpServers": {
    "{service}": {
      "type": "http",
      "url": "https://{service}-mcp-production.up.railway.app/mcp",
      "headers": {}
    }
  }
}
```

**OAuth (token in env):**
```json
{
  "mcpServers": {
    "{service}": {
      "type": "http",
      "url": "https://{service}-mcp-production.up.railway.app/mcp",
      "headers": { "Authorization": "Bearer ${SERVICE_OAUTH_TOKEN}" }
    }
  }
}
```

Always use `${ENV_VAR}` syntax — never hardcode credentials.

## plugin.json — Required Fields

```json
{
  "name": "{service}",
  "version": "0.1.0",
  "description": "One sentence describing what the service does and its key capabilities.",
  "author": { "name": "Company Name", "url": "https://company.com" },
  "homepage": "https://github.com/soapboxbuild/{service}-mcp",
  "license": "Apache-2.0"
}
```

- `name`: kebab-case, matches the plugin registry ID
- `version`: semantic version, start at `0.1.0`
- `description`: user-facing, shown in the marketplace
- `author`: the upstream API provider, not Soapbox
- `homepage`: the GitHub repo URL

## marketplace.json — Soapbox Marketplace Listing

```json
{
  "name": "{service}-plugins",
  "owner": { "name": "Soapbox", "url": "https://soapbox.build" },
  "plugins": [{
    "name": "{service}",
    "source": { "source": "github", "repo": "soapboxbuild/{service}-mcp" },
    "description": "Short description for marketplace card.",
    "version": "0.1.0"
  }]
}
```

Soapbox uses this file to discover and index plugins. The `source.repo` must match the GitHub repo path exactly.

## Writing a SKILL.md

The SKILL.md teaches Claude agents how to use the MCP server. A good SKILL.md includes:

1. **Frontmatter**: `name` and `description` fields. The description is the trigger — write it to match what users will ask ("Use when asked about X, Y, Z").

2. **Tool inventory**: List every MCP tool with a one-line description. Format: `` `tool_name` — What it does ``.

3. **Auth setup**: How to get credentials and where to configure them in Soapbox.

4. **Key workflows**: Step-by-step sequences for the 2-3 most common multi-tool workflows. This is the most valuable section — it prevents agents from making mistakes on common tasks.

5. **Data interpretation**: If the service returns numeric data (scores, emissions, usage), include interpretation guidance (e.g., what an ENERGY STAR score of 75 means).

Keep it under 400 lines. Agents read the whole file before acting.

## Writing Commands

Commands are slash commands for the 3-5 most common operations. Each command file:

```markdown
---
description: Short description shown in command picker
argument-hint: [what arguments this command takes]
---
Step-by-step instructions for Claude to follow.
1. Call tool_name with these parameters
2. Process the result
3. Present to user in this format
$ARGUMENTS
```

Naming conventions:
- Use the main operation as the filename: `bills.md`, `score.md`, `upload.md`
- `argument-hint` shows up in the Claude Code UI — keep it brief and helpful
- `$ARGUMENTS` passes user-provided arguments through to the instructions

## Logo / Favicon

Always try to get the real company favicon:
```bash
# Try SVG first
curl -sL https://company.com/favicon.svg -o logo.svg 2>/dev/null
# Fall back to ICO
curl -sL https://company.com/favicon.ico -o logo.ico 2>/dev/null
# Check size (should be > 100 bytes)
wc -c logo.ico
```

If both fail, use this fallback SVG template (replace color and letter):
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100">
  <rect width="100" height="100" rx="18" fill="#0066CC"/>
  <text x="50" y="65" font-size="50" text-anchor="middle" fill="white" font-family="sans-serif" font-weight="bold">A</text>
</svg>
```

Pick a color from the company's brand palette.

## Adding to the Soapbox Plugin Registry

After creating the repo, add an entry to `apps/web/src/lib/plugin-registry.ts` in the soapbox-platform repo:

```typescript
{
  id: '{service}',
  name: 'Display Name',
  description: 'User-facing description for the settings panel.',
  icon: '🔌',
  iconUrl: '/icons/{service}.svg',
  author: 'Company Name',
  category: 'energy' | 'productivity' | 'finance' | ...,
  mcp_url: 'https://{service}-mcp-production.up.railway.app/mcp',
  mcp_auth_type: 'api_key' | 'bearer' | 'none',
  skills_repo: 'soapboxbuild/{service}-mcp',
  prompt_addition: ''
}
```

Key fields:
- `mcp_url`: the Railway production URL for the MCP server
- `mcp_auth_type`: how agents authenticate (`api_key` prompts for a key in Settings)
- `skills_repo`: GitHub repo path — Soapbox fetches SKILL.md and commands from here
- `prompt_addition`: extra text injected into the system prompt when this plugin is enabled (usually empty)

## Portability: Claude Code vs Soapbox Agents

The same repo works in two environments without changes:

| Surface | How it connects | Config file used |
|---------|----------------|-----------------|
| Claude Code (local) | Reads `.mcp.json` from repo root | `.mcp.json` |
| Soapbox managed agents | Fetches `skills_repo` at runtime | `skills/{name}/SKILL.md` + `commands/*.md` |

In Claude Code, the user sets the `${SERVICE_API_KEY}` env var. In Soapbox, the user enters their API key in Settings → Plugins, and Soapbox injects it as a header at the MCP proxy layer.

## Naming Conventions

- Repo name: `{service}-mcp` (e.g., `arcadia-mcp`, `nectar-mcp`)
- Plugin name in plugin.json: `{service}` or `{service}-{qualifier}` (e.g., `arcadia-arc`, `energy-star-pm`)
- Skills directory: `skills/{service}/SKILL.md`
- Registry ID: matches plugin name

## Testing Checklist

Before pushing, verify:
- [ ] `.mcp.json` loads in Claude Code without errors (`/mcp` to check)
- [ ] All env var references use `${VAR_NAME}` syntax
- [ ] `plugin.json` has all required fields (name, version, description, author, homepage, license)
- [ ] `marketplace.json` source.repo matches the actual GitHub repo
- [ ] `SKILL.md` description triggers correctly for the intended use cases
- [ ] Each command has a description and argument-hint in frontmatter
- [ ] Logo file exists and is > 100 bytes
- [ ] Registry entry in plugin-registry.ts has mcp_url, mcp_auth_type, and skills_repo
- [ ] `git push` succeeds to soapboxbuild org
