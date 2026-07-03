# Agent Skills

ASP Agent Skills is a capability package for skill-aware agents. It exposes ASP Case, Alert, Artifact, SIEM, CMDB, threat intelligence, Playbook, and development helper workflows as reusable skills.

The skills runtime uses the `asp` command as the boundary. Agents access the ASP Agent Operations API through `asp-cli` and prefer `--output json` for stable structured results. It does not depend on MCP environment variables or the old plugin installation flow.

## Install

Install ASP CLI first:

```powershell
pipx install asp-cli
```

Configure the ASP URL and API key:

```powershell
asp auth login --api-url https://asp.example.com --api-key asp_xxx
asp doctor --output json
```

Install the skill registry:

```bash
npx skills@latest add FunnyWolf/asp-marketplace
```

Install and run [`asp-setup`](skills/asp-setup/) first:

```text
/asp-setup
```

## Skill Catalog

| Category | Skills |
|----------|--------|
| Setup | [`asp-setup`](skills/asp-setup/) |
| Records | [`asp-case`](skills/asp-case/), [`asp-alert`](skills/asp-alert/), [`asp-artifact`](skills/asp-artifact/), [`asp-comment`](skills/asp-comment/), [`asp-file`](skills/asp-file/), [`asp-knowledge`](skills/asp-knowledge/), [`asp-enrichment`](skills/asp-enrichment/), [`asp-playbook`](skills/asp-playbook/) |
| Integrations | [`asp-siem-search`](skills/asp-siem-search/), [`asp-siem-index-yaml`](skills/asp-siem-index-yaml/), [`asp-siem-rule`](skills/asp-siem-rule/), [`asp-cmdb`](skills/asp-cmdb/), [`asp-threat-intelligence`](skills/asp-threat-intelligence/) |
| Authoring | [`asp-module-creator`](skills/asp-module-creator/), [`asp-playbook-creator`](skills/asp-playbook-creator/) |
| Investigation Workflows | [`asp-case-investigation`](skills/asp-case-investigation/), [`asp-artifact-investigation`](skills/asp-artifact-investigation/), [`asp-threat-hunting`](skills/asp-threat-hunting/) |

## Usage Rules

- Read operations may be invoked by the agent when they match the user's request.
- Create, update, upload, comment, enrich, and Playbook execution operations require explicit user authorization.
- Automation and investigation workflows should prefer JSON output, such as `asp case list --output json`.
- Do not write API keys into skill files, repository files, or prompts.
