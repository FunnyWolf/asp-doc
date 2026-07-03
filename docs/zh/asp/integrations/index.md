# 集成

ASP 当前文档保留以下集成入口：

| 集成 | 说明 |
|------|------|
| [MCP](mcp/) | Model Context Protocol，让 LLM 通过标准化接口操作 ASP。 |
| [Agent Skills](agent-skills/) | 通过 `asp-cli` 和 skills.sh registry，让支持 skills 的 Agent 使用 ASP 的 Case、Alert、Artifact、SIEM、Playbook 等能力。 |

MCP 仍然是独立集成入口；新的 Agent Skills 运行时使用 `asp` 命令和 Agent Operations API，不依赖 MCP 环境变量或旧插件安装流程。
