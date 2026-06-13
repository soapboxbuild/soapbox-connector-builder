---
description: Audit an existing connector plugin for completeness and standards compliance
argument-hint: [repo path or GitHub URL]
---
Audit this connector plugin against the soapbox-connector-builder standard:

Check for:
- [ ] .mcp.json with correct URL and auth pattern
- [ ] .claude-plugin/plugin.json with all required fields
- [ ] .claude-plugin/marketplace.json
- [ ] skills/{name}/SKILL.md with tool list and auth setup
- [ ] 3+ commands/*.md covering key operations
- [ ] Logo file (logo.svg or logo.ico)
- [ ] README.md with setup instructions

Report: what's missing, what needs improvement.
$ARGUMENTS
