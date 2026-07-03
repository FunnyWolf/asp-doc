# asp-cmdb

`asp-cmdb` queries ASP CMDB context. Use it to retrieve asset, identity, owner, business-system, and internal environment information.

## Invocation

```text
/asp-cmdb
```

The agent queries internal asset context through `asp cmdb lookup ... --output json`.

## Common Examples

```text
/asp-cmdb look up asset information for IP Address 1.2.3.4
```

```text
/asp-cmdb find the owner and business system for this host
```

```text
/asp-cmdb decide whether the current artifact belongs to a core production asset
```

Related CLI command:

```powershell
asp cmdb lookup "IP Address" 1.2.3.4 --output json
```
