# 问题跟踪器：本地 Markdown

本仓库的工单与 PRD 以 Markdown 文件形式存放在 `.scratch/` 目录下。

## 约定

- 每个功能一个目录：`.scratch/<feature-slug>/`
- PRD 文件：`.scratch/<feature-slug>/PRD.md`
- 实现类工单：`.scratch/<feature-slug>/issues/<NN>-<slug>.md`，编号从 `01` 起
- 分诊状态写在工单文件顶部附近的 `Status:` 行（角色字符串见 `triage-labels.md`）
- 讨论与评论追加在文件末尾的 `## Comments` 标题下

## 当 skill 要求「发布到问题跟踪器」

在 `.scratch/<feature-slug>/` 下创建新文件（如目录不存在则先创建）。

## 当 skill 要求「获取相关工单」

读取用户给出的路径或编号对应的文件。用户通常会直接提供路径或工单编号。
