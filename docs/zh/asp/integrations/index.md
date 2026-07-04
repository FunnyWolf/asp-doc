# 集成

ASP 当前推荐通过 CLI 和 Skills 集成 Harness Agent 与命令行自动化：

| 集成 | 说明 |
|------|------|
| [CLI](cli/) | 提供 `asp` 命令，用于认证、查询 ASP 资源、运行 Playbook、查询 SIEM / 威胁情报 / CMDB，并为自动化和 Skills 提供稳定 JSON 输出。 |
| [Skills](skills/) | 通过 `asp-cli` 和 skills.sh registry，让 Harness Agent 使用 ASP 的 Case、Alert、Artifact、SIEM、Playbook 等能力。 |

## 下一步

- [CLI](cli/) — 安装并配置 `asp` 命令。
- [Skills](skills/) — 让 Harness Agent 使用 ASP 能力。
- [SIEM Search](skills/asp-siem-search/) — 了解 Harness Agent 如何查询 SIEM 日志。
