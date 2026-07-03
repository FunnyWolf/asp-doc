# asp-artifact

`asp-artifact` queries and analyzes ASP artifacts. Use it for investigation pivots around IPs, users, hosts, domains, URLs, hashes, and similar entities.

## Invocation

```text
/asp-artifact
```

The agent finds entity records through `asp artifact ... --output json`.

## Common Examples

```text
/asp-artifact find all IP Address artifacts
```

```text
/asp-artifact show artifact_000001
```

```text
/asp-artifact decide which cases or alerts we can pivot to from this IOC
```

Related CLI commands:

```powershell
asp artifact list --type "IP Address" --output json
asp artifact show artifact_000001 --output json
```
