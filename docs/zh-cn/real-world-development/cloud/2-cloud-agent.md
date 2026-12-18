---
title: "练习 2 - 分配议题给云智能体"
description: "将 GitHub 议题分配给 Copilot 云智能体，并监控其异步工作。"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot 云智能体可异步处理 GitHub 议题，并创建拉取请求供你审查。

## 准备议题

1. 打开 Tailspin Toys 存储库的议题列表。
2. 选择一个范围明确、验收标准清楚的议题。
3. 确认议题不需要本地密钥或无法在云环境中完成的外部操作。

## 分配给 Copilot

在议题右侧的 **Assignees** 区域选择 Copilot，或使用议题中的智能体操作。

分配后，智能体会：

- 探索存储库并读取指令。
- 在后台创建分支或工作树。
- 修改代码并运行可用检查。
- 创建拉取请求。

在智能体仪表板中监控会话状态和工具活动。若发现范围偏差，可发送补充说明。

> [!WARNING]
> 不要将生产密钥、个人数据或其他敏感内容放入议题或提示词。云智能体创建的拉取请求仍需人工审查。

## 下一步

继续学习[练习 3：自定义智能体][next-lesson]。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
