---
slug: zh-cn/real-world-development/cloud
title: "GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[**GitHub Copilot 云智能体**](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent) 可让 GitHub Copilot 在云端异步工作。你在 GitHub 上分配工作，云智能体会在后台处理：探索存储库、修改文件并创建拉取请求，而你可以继续处理其他事务。

在这些练习中，你会先添加云智能体遵循的自定义指令，再分配一个 GitHub 议题并让智能体实现相应功能。你会审查并使用自定义智能体来调整工作方式、在智能体仪表板中监控和引导会话，最后审查拉取请求并迭代改进结果。

## 练习

| 练习 | 主题 | 说明 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建存储库和 codespace |
| [1. 自定义指令][ex1] | 上下文 | 添加云智能体遵循的自定义指令 |
| [2. 云智能体][ex2] | 异步智能体 | 将议题分配给 Copilot 云智能体 |
| [3. 自定义智能体][ex3] | 专用智能体 | 审查并使用自定义智能体 |
| [4. 管理智能体][ex4] | 监控 | 监控并引导智能体会话 |
| [5. 迭代][ex5] | 审阅 | 审查 PR、迭代 Copilot 的工作并选择后续步骤 |

## 先决条件

参加本工作坊前，请确保具备：

- [ ] 拥有有效 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划的 GitHub 帐户
- [ ] 已为账户或组织启用 Copilot 云智能体

> [!TIP]
> 没有付费计划？通过验证的学生可通过 [GitHub Education][callout-student-plan-education] 免费获取 GitHub Copilot。**Copilot Student** 计划包含本工作坊所需的智能体、MCP、代码审查和 Copilot CLI 功能，因此可以完成所有学习路径。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> 云智能体适用于 **Copilot Student、Pro、Pro+、Business 和 Enterprise**；Copilot Free 除外。使用 Copilot Business 或 Enterprise 时，管理员必须为组织启用云智能体。

> [!NOTE]
> 本工作坊不涉及 MCP。若要使用 Copilot MCP 服务器，请参阅 [CLI 工作坊](../cli/)或 [VS Code 工作坊](../vscode/)。

## 开始学习

[**从练习 0：先决条件开始 →**][ex0]

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
