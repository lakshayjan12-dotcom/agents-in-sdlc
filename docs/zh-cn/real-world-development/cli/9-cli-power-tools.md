---
title: "第 9 课 - GitHub Copilot CLI 高级工具"
description: "探索上下文管理、模型选择、会话共享，以及可选的并行工作和云智能体委派。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI 提供了许多斜杠命令，用于查看上下文、切换模型、共享会话和执行高级操作。

本课将介绍如何：

- 使用 `/context` 和 `/compact` 管理会话上下文。
- 使用 `/model` 查看并选择模型。
- 使用 `/share` 导出或共享会话。
- 使用可选命令扩展并行工作或委派给云智能体。

## 管理上下文

从存储库根目录启动 Copilot CLI，然后输入：

```plaintext
/context
```

查看模型、令牌用量以及上下文的组成。需要压缩当前对话时，输入：

```plaintext
/compact
```

再次运行 `/context` 可查看压缩后的结果。

> [!NOTE]
> Copilot 会在上下文窗口接近上限时自动压缩。切换到无关任务时，可使用 `/clear` 或 `/new` 开始全新对话。

## 选择模型

输入：

```plaintext
/model
```

查看可用模型及用量信息。可保留当前模型、选择其他模型，或按 <kbd>Esc</kbd>关闭列表。

## 共享会话

输入 `/help` 查看当前版本的 `/share`选项。可导出为 Markdown 或 HTML 文件、创建共享链接或发布 GitHub gist。

导出前先审查内容。会话可能包含提示词、回复和项目细节；不要发布团队无意共享的存储库或对话内容。

## 可选：并行工作或委派

- `/fleet` 可将独立子任务分配给多个子智能体并行运行。
- `/worktree` 可为独立任务创建隔离工作树。
- `/delegate` 可将任务委派给异步工作的 Copilot 云智能体。

这些命令可能创建额外工作树或远程工作。先提出范围明确的新任务，再通过正常工作流审查结果。

## 总结与后续步骤

你已经了解如何使用斜杠命令管理上下文、选择模型、共享会话和委派任务。继续学习[第 10 课：总结与后续步骤][next-lesson]。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 上下文管理][context-management]
- [关于 Copilot 云智能体][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
