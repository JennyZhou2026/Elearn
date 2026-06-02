# Elearn

## Agent skills

本仓库已安装 [mattpocock/skills](https://github.com/mattpocock/skills) 工程类 skills。下列配置供 agent 读取，详细说明见 `docs/agents/`。

### Issue tracker（问题跟踪器）

工单与 PRD 以本地 Markdown 存放在 `.scratch/`。详见 `docs/agents/issue-tracker.md`。

### Triage labels（分诊标签）

五个标准分诊角色与 `Status:` / 标签字符串的映射。详见 `docs/agents/triage-labels.md`。

### Domain docs（领域文档）

单上下文布局：根目录 `CONTEXT.md` + `docs/adr/`（文件可按需由 `/grill-with-docs` 创建）。详见 `docs/agents/domain.md`。
