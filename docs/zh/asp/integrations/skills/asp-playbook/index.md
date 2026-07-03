# asp-playbook

`asp-playbook` 用于管理 ASP Playbook 自动化，适合列出模板、查看运行记录，或在明确授权后执行 Playbook。

## 调用方式

```text
/asp-playbook
```

执行 Playbook 属于自动化写操作，需要用户明确授权。

## 常见调用样例

```text
/asp-playbook 列出当前可运行的 playbook 模板
```

```text
/asp-playbook 查看 case_000001 的 playbook 运行记录
```

```text
/asp-playbook 对 case_000001 执行 collect_case_context，输入使用 prompt.md
```

对应 CLI 命令：

```powershell
asp playbook template list --output json
asp playbook list --case-id case_000001 --output json
asp playbook run collect_case_context case_000001 --user-input-file prompt.md --output json
```
