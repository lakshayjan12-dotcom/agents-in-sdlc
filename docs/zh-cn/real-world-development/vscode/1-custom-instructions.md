---
title: "练习 1 - 添加自定义指令"
description: "在 VS Code 中添加存储库指令并验证 Copilot 是否遵循项目约定。"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

自定义指令可帮助 Copilot 理解项目的技术栈、编码风格和文档要求。

## 查看指令

在 VS Code 中打开：

- `.github/copilot-instructions.md`
- `.github/instructions/*.instructions.md`

确认 `.github/copilot-instructions.md` 的内容适用于整个存储库，而特定指令文件是否通过 `applyTo` 限定到相应文件。

## 添加约定

添加简洁、可验证的要求，例如：

- 注释说明意图和不明显决策。
- 导出函数使用 TSDoc/JSDoc。
- Astro 组件记录 `Props`。
- 保留现有格式和 lint 配置。
- 修改后运行相关测试。

## 验证效果

在 Copilot Chat 中提出一个不涉及复杂业务逻辑的任务，要求智能体遵循指令。审查差异，确认它是否遵循文档、注释和格式要求。

> [!NOTE]
> 指令只应包含稳定且长期适用的项目约定，不要把一次性任务细节写入全局指令。

## 下一步

继续学习[练习 2：代理模式][next-lesson]。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
