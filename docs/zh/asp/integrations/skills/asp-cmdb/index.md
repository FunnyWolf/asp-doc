# asp-cmdb

`asp-cmdb` 用于查询 ASP CMDB 上下文，适合获取资产、身份、负责人、业务系统和内部环境信息。

## 调用方式

```text
/asp-cmdb
```

Agent 会通过 `asp cmdb lookup ... --output json` 查询内部资产上下文。

## 常见调用样例

```text
/asp-cmdb 查询 IP Address 1.2.3.4 的资产信息
```

```text
/asp-cmdb 查询这个主机对应的负责人和业务系统
```

```text
/asp-cmdb 判断当前 artifact 是否属于核心生产资产
```

对应 CLI 命令：

```powershell
asp cmdb lookup "IP Address" 1.2.3.4 --output json
```
