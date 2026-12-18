---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "探索存储库指令，添加编码和文档标准，并将其应用于筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-07-09
---

使用生成式 AI 时，上下文至关重要。[指令文件][instruction-files]不仅说明需要什么代码，还说明代码应如何组织。

本课将介绍如何：

- 找到作用于整个存储库和特定文件类型的指令。
- 更新指令以确保遵循编码标准。
- 验证智能体是否遵循更新后的要求。

## 指令文件

自定义指令可以向 Copilot 提供上下文、偏好和项目约定。它们分为两类：

- `.github/copilot-instructions.md`：包含适用于整个存储库请求的全局上下文。
- `.github/instructions/*.instructions.md`：可通过 `applyTo` 限定适用于特定任务或文件类型。

> [!NOTE]
> 指令应说明项目使用的技术、首选结构、注释要求和现有验证方式。不要在指令中存放敏感信息或临时凭据。

## 场景

Tailspin Toys 要求注释说明意图和不明显的决策，而不是复述代码；`db/` 和 `src/lib/` 中导出的函数应记录用途、参数和返回值；可复用的 Astro 组件应记录其 `Props` 契约，并同步更新相关注释。

## 更新并验证指令

1. 阅读现有 `.github/copilot-instructions.md` 和相关的 `.instructions.md` 文件。
2. 添加文档要求和最小必要的质量规则。
3. 说明哪些文件或文件类型应遵循这些规则。
4. 再次运行筛选功能的相关任务，并审查智能体是否遵循指令。

例如，可要求：

- 注释只解释意图和不明显的决策。
- 导出函数使用 TSDoc/JSDoc。
- 保持现有格式和 lint 配置。
- 修改组件时同步更新相应文档。

## 总结与后续步骤

你已经更新了项目指令，并验证了 Copilot 使用这些上下文后的行为。继续学习[第 5 课：Agent Skills][next-lesson]。

[instruction-files]: https://docs.github.com/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
