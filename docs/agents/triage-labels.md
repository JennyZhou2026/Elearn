# 分诊标签

工程 skills 使用五个标准分诊角色。本文件将这些角色映射为本仓库实际使用的标签/状态字符串。

| mattpocock/skills 角色 | 本仓库标签/Status | 含义 |
| ---------------------- | ----------------- | ---- |
| `needs-triage` | `needs-triage` | 维护者需要评估此工单 |
| `needs-info` | `needs-info` | 等待报告者补充信息 |
| `ready-for-agent` | `ready-for-agent` | 已写清规格，可供 AFK agent 领取 |
| `ready-for-human` | `ready-for-human` | 需要人工实现 |
| `wontfix` | `wontfix` | 不予处理 |

当 skill 提到某个角色（例如「应用 AFK-ready 分诊标签」）时，使用上表中对应的字符串。

本地 Markdown 跟踪器：在工单文件的 `Status:` 行写入右侧列的值。

若你日后改用 GitHub/GitLab 标签且命名不同，请编辑右侧列以匹配实际配置。
