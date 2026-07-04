# Skills

ASP Skills is a capability package for Harness Agents. It exposes ASP Case, Alert, Artifact, SIEM, CMDB, threat intelligence, Playbook, and development helper workflows as reusable skills.

The skills runtime uses the `asp` command as the boundary. Agents access the ASP Agent Operations API through `asp-cli` and prefer `--output json` for stable structured results. It does not require the old plugin installation flow or server-protocol environment variables.

## Install

Complete [ASP CLI](../cli/) installation, login, and connectivity verification first.

Install the skill registry:

```bash
npx skills@latest add FunnyWolf/asp-marketplace
```

Install and run [`asp-setup`](asp-setup/) first:

```text
/asp-setup
```

## Skill Catalog

| Category | Skills |
|----------|--------|
| Setup | [`asp-setup`](asp-setup/) |
| Records | [`asp-case`](asp-case/), [`asp-alert`](asp-alert/), [`asp-artifact`](asp-artifact/), [`asp-comment`](asp-comment/), [`asp-file`](asp-file/), [`asp-knowledge`](asp-knowledge/), [`asp-enrichment`](asp-enrichment/), [`asp-playbook`](asp-playbook/) |
| Integrations | [`asp-siem-search`](asp-siem-search/), [`asp-siem-index-yaml`](asp-siem-index-yaml/), [`asp-siem-rule`](asp-siem-rule/), [`asp-cmdb`](asp-cmdb/), [`asp-threat-intelligence`](asp-threat-intelligence/) |
| Authoring | [`asp-module-creator`](asp-module-creator/), [`asp-playbook-creator`](asp-playbook-creator/) |
| Investigation Workflows | [`asp-case-investigation`](asp-case-investigation/), [`asp-artifact-investigation`](asp-artifact-investigation/), [`asp-threat-hunting`](asp-threat-hunting/) |

## Usage Rules

- Read operations may be invoked by the agent when they match the user's request.
- Create, update, upload, comment, enrich, and Playbook execution operations require explicit user authorization.
- Automation and investigation workflows should prefer JSON output, such as `asp case list --output json`.
- Do not write API keys into skill files, repository files, or prompts.

## Next Steps

- [Setup](asp-setup/) — Check CLI login and basic configuration in the agent environment.
- [Case](asp-case/) — Let Harness Agents query and update Cases.
- [SIEM Search](asp-siem-search/) — Let Harness Agents query Splunk / ELK logs.
- [Module Creator](asp-module-creator/) — Help write custom Modules.
