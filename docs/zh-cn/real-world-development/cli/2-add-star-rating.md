---
title: "第 2 课 - 添加星级评分：快速上手"
description: "在 GitHub Copilot CLI 中启动第一个智能体会话，对游戏卡片进行小改动，并通过第一个拉取请求合并更改。"
authors:
  - geektrainer
lastUpdated: 2026-07-09
---

本课将启动 Copilot CLI 智能体会话，为游戏卡片显示现有星级评分，并审查和合并首个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都有星级评分，详情页已经显示评分，但主页卡片只显示标题、类别、发行商和说明。你将让 Copilot 在每张卡片上显示现有评分；缺少评分时显示“暂无评分”。

## 启动会话并请求更改

1. 返回 codespace，并在存储库根目录启动 Copilot CLI。
2. 通过以下提示词请求范围明确的修改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

3. 审查智能体修改的文件和差异。
4. 在本地运行应用并检查卡片显示。
5. 运行现有测试或质量检查。

## 创建并合并拉取请求

审查智能体工作后，为更改创建拉取请求。检查标题、说明、差异和必需检查，确认无误后合并。

> [!NOTE]
> 不要合并不完整或未经审查的更改。优先检查评分为数值、评分为 `null` 和现有布局这三种情况。

## 总结与后续步骤

你已经使用 Copilot CLI 完成了首次小型智能体变更，审查了差异、运行了检查，并合并了第一个拉取请求。继续学习[第 3 课：智能体模式][next-lesson]。

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
