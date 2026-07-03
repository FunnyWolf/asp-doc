# Integrations

ASP currently keeps these integration entry points:

| Integration | Description |
|-------------|-------------|
| [MCP](mcp/) | Model Context Protocol, allows LLMs to operate ASP through a standardized interface. |
| [Agent Skills](agent-skills/) | Uses `asp-cli` and the skills.sh registry to let skill-aware agents use ASP Case, Alert, Artifact, SIEM, Playbook, and other capabilities. |

MCP remains an independent integration entry point. The new Agent Skills runtime uses the `asp` command and the Agent Operations API; it does not depend on MCP environment variables or the old plugin installation flow.
