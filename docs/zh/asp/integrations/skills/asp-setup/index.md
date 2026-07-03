# asp-setup

`asp-setup` 用于配置 ASP CLI 认证，并确认当前 Agent 可以访问 ASP 平台。首次安装 skills 后应优先运行它。

## 调用方式

```text
/asp-setup
```

该 skill 会引导安装 `asp-cli`、执行 `asp auth login`，并用 `asp doctor --output json` 验证连接。

## 常见调用样例

```text
/asp-setup 检查本机是否已经安装 asp-cli
```

```text
/asp-setup 使用 https://asp.example.com 和我的 API Key 完成登录
```

```text
/asp-setup 验证当前账号是否能访问 ASP
```

对应 CLI 命令：

```powershell
pipx install asp-cli
asp auth login --api-url https://asp.example.com --api-key asp_xxx
asp doctor --output json
```
