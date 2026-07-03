# asp-alert

`asp-alert` manages ASP alerts. Use it to list, inspect, review, or triage alert context.

## Invocation

```text
/asp-alert
```

The agent reads alerts through `asp alert ... --output json`.

## Common Examples

```text
/asp-alert list alerts under case_000001
```

```text
/asp-alert show details for alert_000001
```

```text
/asp-alert help decide whether alert_000001 should be escalated
```

Related CLI commands:

```powershell
asp alert list --case-id case_000001 --output json
asp alert show alert_000001 --output json
```
