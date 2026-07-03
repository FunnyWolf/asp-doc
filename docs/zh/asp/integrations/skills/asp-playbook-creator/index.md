# asp-playbook-creator

`asp-playbook-creator` 用于创建或改进 ASP Playbook，适合编写 LLM 分析类或 SOAR 自动化处理类 Playbook。

## 调用方式

```text
/asp-playbook-creator
```

该 skill 会按当前后端约定生成 `backend/custom/playbooks/` 下的 Playbook，并在需要时使用 `backend/custom/data/playbooks/<slug>/System_zh.md` 作为提示词文件。

## 常见调用样例

```text
/asp-playbook-creator 创建一个 case_summary LLM 分析 playbook
```

```text
/asp-playbook-creator 创建一个 CMDB enrichment 自动化 playbook
```

```text
/asp-playbook-creator 检查现有 playbook 是否符合当前 BasePlaybook 约定
```

对应 CLI 命令：

```powershell
asp playbook template list --output json
asp playbook run collect_case_context case_000001 --user-input-file prompt.md --output json
```
