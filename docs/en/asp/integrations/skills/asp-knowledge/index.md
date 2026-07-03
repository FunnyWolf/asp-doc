# asp-knowledge

`asp-knowledge` searches, views, or updates ASP Knowledge records. Use it to reuse internal experience, SOPs, historical patterns, and analyst knowledge.

## Invocation

```text
/asp-knowledge
```

Updating knowledge is a write operation and requires an explicit user request.

## Common Examples

```text
/asp-knowledge search for phishing knowledge
```

```text
/asp-knowledge show knowledge_000001
```

```text
/asp-knowledge update knowledge_000001 from note.md
```

Related CLI commands:

```powershell
asp knowledge search phishing --output json
asp knowledge show knowledge_000001 --output json
asp knowledge update knowledge_000001 --body-file note.md --output json
```
