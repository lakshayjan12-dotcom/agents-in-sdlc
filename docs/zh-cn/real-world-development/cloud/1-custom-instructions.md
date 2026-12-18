---
title: "练习 1 - 添加自定义指令"
description: "为 GitHub Copilot 云智能体添加存储库级上下文和编码约定。"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

云智能体分配任务时也应遵循项目约定。你将添加自定义指令，说明 Tailspin Toys 的技术栈、文档要求和质量标准。

## 探索指令文件

查看存储库中的 `.github/copilot-instructions.md` 和 `.github/instructions/*.instructions.md`。

- `.github/copilot-instructions.md` 面向整个存储库。
- `.instructions.md` 可通过 `applyTo` 限定到特定文件或语言。

## 添加项目约定

在仓库中添加或更新指令，明确：

- 注释应说明意图和不明显决策。
- 导出函数应记录用途、参数和返回值。
- Astro 组件应记录 `Props` 契约。
- 必须保留现有格式和 lint 配置。
- 提交前应运行相关测试。

提交并推送指令后，将后续议题分配给云智能体，确认智能体会读取这些上下文。

> [!NOTE]
> 指令应简洁、可操作且与存储库实际结构一致；不要加入过时或与任务无关的要求。

## 下一步

继续学习[练习 2：云智能体][next-lesson]。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
