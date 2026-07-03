# asp-knowledge

`asp-knowledge` 用于检索、查看或更新 ASP Knowledge 记录，适合复用内部经验、SOP、历史模式和分析师知识。

## 调用方式

```text
/asp-knowledge
```

更新知识属于写操作，需要用户明确要求。

## 常见调用样例

```text
/asp-knowledge 搜索 phishing 相关知识
```

```text
/asp-knowledge 查看 knowledge_000001
```

```text
/asp-knowledge 用 note.md 更新 knowledge_000001
```

对应 CLI 命令：

```powershell
asp knowledge search phishing --output json
asp knowledge show knowledge_000001 --output json
asp knowledge update knowledge_000001 --body-file note.md --output json
```
