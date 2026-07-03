# asp-playbook

`asp-playbook` manages ASP Playbook automation. Use it to list templates, view run history, or execute Playbooks after explicit authorization.

## Invocation

```text
/asp-playbook
```

Executing a Playbook is an automation write operation and requires explicit user authorization.

## Common Examples

```text
/asp-playbook list runnable playbook templates
```

```text
/asp-playbook show playbook runs for case_000001
```

```text
/asp-playbook run collect_case_context on case_000001 using prompt.md
```

Related CLI commands:

```powershell
asp playbook template list --output json
asp playbook list --case-id case_000001 --output json
asp playbook run collect_case_context case_000001 --user-input-file prompt.md --output json
```
