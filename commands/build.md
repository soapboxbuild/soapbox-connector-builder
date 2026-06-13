---
description: Build a new MCP connector plugin following the Soapbox standard
argument-hint: [service name, MCP server URL, and auth type (api_key/bearer/oauth/none)]
---
Build a new connector plugin for this service following the soapbox-connector-builder standard:

1. Create directory structure: commands/, skills/{name}/, .claude-plugin/
2. Write .mcp.json with the MCP server URL and auth headers
3. Write skills/{name}/SKILL.md listing all MCP tools and usage patterns
4. Write commands/*.md for the 3-5 most common operations
5. Fetch company favicon for logo (try favicon.ico, then /favicon.svg)
6. Write plugin.json and marketplace.json
7. Commit and push to soapboxbuild/{name}-mcp

$ARGUMENTS
