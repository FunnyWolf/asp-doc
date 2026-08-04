# ASP CLI

ASP CLI provides the `asp` command for analysts, automation scripts, and Harness Agents to access ASP from the command line. It supports authentication, resource queries, comments and files, Playbook execution, SIEM queries, threat intelligence, CMDB lookups, and other common tasks. It is also the stable command boundary used by Skills to call the ASP Agent Operations API.

## Install

Install `pipx` first.

### macOS

```bash
brew install pipx
pipx ensurepath
```

### Linux

```bash
python3 -m pip install --user pipx
python3 -m pipx ensurepath
```

### Windows

```powershell
scoop install pipx
pipx ensurepath
```

For more detailed installation instructions, see the [full pipx documentation](https://pipx.pypa.io/stable/how-to/install-pipx/).

Install ASP CLI with `pipx`:

```powershell
pipx install asp-cli
```

### Upgrade

Upgrade to the latest version:

```powershell
pipx upgrade asp-cli
```

Install or downgrade to a specific version:

```powershell
pipx install asp-cli==0.5.0 --force
```

After installation, check the command help:

```powershell
asp --help
```

## Login and verify

Log in with your ASP URL and personal API key:

```powershell
asp auth login --api-url https://asp.example.com --api-key asp_xxx
```

Verify local configuration and server connectivity:

```powershell
asp doctor --output json
```

## Output format

The default output is optimized for human reading. For scripts, automation, and Skills, prefer explicit JSON output:

```powershell
asp case list --output json
```

## Common features

| Scenario | Common commands | Purpose |
|----------|-----------------|---------|
| Auth and configuration | `asp auth status`, `asp doctor` | Check the current login state and server connectivity. |
| Case / Alert / Artifact | `asp case list`, `asp case show case_000001 --include-related`, `asp alert list`, `asp artifact show artifact_000001` | Query core investigation records, related Alerts, and direct Case relationship summaries. |
| Comment / File | `asp comment list case_000001`, `asp comment add case_000001 --body "..."`, `asp file upload ./evidence.txt`, `asp file read-text <file_key>` | Read discussions, add comments, upload files, or read attachments. |
| Playbook | `asp playbook template list`, `asp playbook run investigation case_000001 --user-input "..."` | List runnable templates and trigger Case automation tasks. |
| SIEM | `asp siem schema list`, `asp siem search keyword "powershell" --from 2026-07-01T00:00:00Z --to 2026-07-02T00:00:00Z`, `asp siem query spl "index=main | head 10" --from ... --to ...` | Inspect log schema, run keyword searches, or execute raw SPL / ES|QL queries. |
| Threat Intelligence / CMDB | `asp ti query 8.8.8.8 --artifact-type "IP Address" --provider OpenCTI`, `asp cmdb lookup IP 10.0.0.5` | Query IOC reputation and asset context. |
| Knowledge / Enrichment | `asp knowledge search phishing`, `asp enrichment create artifact_000001 --name "TI result" --value malicious` | Search reusable knowledge or write structured enrichment results. |

## View directly related Cases

```powershell
asp case show case_000001 --include-related --output json
```

The JSON `relationships` field contains up to 50 direct relationship summaries and does not recursively expand the other Cases. The CLI currently has no relationship create, update, delete, or Artifact-suggestion command.

See [Related Cases in the Case workspace](../../workspace/case/#related-cases) for the full semantics.

## Next Steps

- [Skills](../skills/) — Let Harness Agents use capabilities provided by ASP CLI.
- [Setup](../skills/asp-setup/) — Check CLI login and basic configuration in the agent environment.
- [Personal Center](../../workspace/personal-center/) — Create a personal API Key for CLI login.
