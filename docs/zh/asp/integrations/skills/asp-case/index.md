# asp-case

`asp-case` 用于管理 ASP 安全 Case，适合列出、查看、审查 Case，或在明确授权后更新 AI 分析字段。

## 调用方式

```text
/asp-case
```

Agent 会通过 `asp case ... --output json` 获取结构化结果。

## 常见调用样例

```text
/asp-case 列出 New 状态的 case
```

```text
/asp-case 查看 case_000001 并总结需要关注的证据
```

```text
/asp-case 用 summary.md 更新 case_000001 的 AI 分析
```

对应 CLI 命令：

```powershell
asp case list --status New --output json
asp case show case_000001 --include-related --output json
asp case update-ai case_000001 --summary-file summary.md --output json
```

使用 `--include-related` 时，Skill 可以读取关联 Alert 和最多 50 条直接 Case 关系摘要。关联 Case 只包含 ID、标题、Status、Severity、Verdict、Assignee、关系方向、Note 和创建信息，不会递归展开。

Case Relationship 只作为调查线索，不会同步两个 Case 的业务字段。当前 CLI 不支持关系 CRUD 或 Artifact 候选查询。

详细说明见 [Case 的 Related Cases](../../../workspace/case/#related-cases)。
