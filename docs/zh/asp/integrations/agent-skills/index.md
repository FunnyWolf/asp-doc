# Agent Skills

ASP Agent Skills 是面向支持 skills 的 Agent 的能力包。它把 ASP 的 Case、Alert、Artifact、SIEM、CMDB、威胁情报、Playbook 和开发辅助能力封装成可复用 skill。

新的 skills 运行时以 `asp` 命令为边界：Agent 通过 `asp-cli` 访问 ASP Agent Operations API，并优先使用 `--output json` 获得稳定结构化结果。它不依赖 MCP 环境变量，也不需要旧插件安装流程。

## 安装

先安装 ASP CLI：

```powershell
pipx install asp-cli
```

配置 ASP 地址和 API Key：

```powershell
asp auth login --api-url https://asp.example.com --api-key asp_xxx
asp doctor --output json
```

再安装 skill registry：

```bash
npx skills@latest add FunnyWolf/asp-marketplace
```

建议先安装并运行 [`asp-setup`](skills/asp-setup/)：

```text
/asp-setup
```

## Skill 目录

| 分类 | Skill |
|------|-------|
| Setup | [`asp-setup`](skills/asp-setup/) |
| Records | [`asp-case`](skills/asp-case/)、[`asp-alert`](skills/asp-alert/)、[`asp-artifact`](skills/asp-artifact/)、[`asp-comment`](skills/asp-comment/)、[`asp-file`](skills/asp-file/)、[`asp-knowledge`](skills/asp-knowledge/)、[`asp-enrichment`](skills/asp-enrichment/)、[`asp-playbook`](skills/asp-playbook/) |
| Integrations | [`asp-siem-search`](skills/asp-siem-search/)、[`asp-siem-index-yaml`](skills/asp-siem-index-yaml/)、[`asp-siem-rule`](skills/asp-siem-rule/)、[`asp-cmdb`](skills/asp-cmdb/)、[`asp-threat-intelligence`](skills/asp-threat-intelligence/) |
| Authoring | [`asp-module-creator`](skills/asp-module-creator/)、[`asp-playbook-creator`](skills/asp-playbook-creator/) |
| Investigation Workflows | [`asp-case-investigation`](skills/asp-case-investigation/)、[`asp-artifact-investigation`](skills/asp-artifact-investigation/)、[`asp-threat-hunting`](skills/asp-threat-hunting/) |

## 使用原则

- 读操作可以由 Agent 根据问题主动调用。
- 创建、更新、上传、评论、富化或执行 playbook 等写操作，需要用户明确授权。
- 自动化和调查场景优先使用 JSON 输出，例如 `asp case list --output json`。
- 不要把 API Key 写入 skill 文件、仓库文件或提示词中。
