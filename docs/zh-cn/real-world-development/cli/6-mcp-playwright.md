---
title: "第 6 课 - 使用 Playwright MCP 验证功能"
description: "配置 Playwright MCP服务器，在浏览器中观察筛选行为，并收集验证证据。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

通过模型上下文协议（MCP），Copilot 可以连接 Playwright 等外部工具。在本课中，你将配置 Playwright MCP 服务器，让 Copilot 操控浏览器验证筛选功能。

本课将介绍如何：

- 添加并启用 Playwright MCP 服务器。
- 使用浏览器观察并验证筛选行为。
- 区分界面问题、数据问题和测试问题。

## 配置 MCP

1. 在 Copilot CLI 中运行 `/mcp`。
2. 添加或选择可用的 Playwright MCP 配置。
3. 确认已成功连接服务器。
4. 如需授权浏览器操作，请审查并接受所需权限。

## 验证筛选功能

要求 Copilot 使用 Playwright 完成以下检查：

- 打开筛选页面并确认初始目录完整。
- 按类别筛选游戏。
- 按发行商筛选游戏。
- 同时组合类别和发行商。
- 清除筛选并确认恢复完整列表。
- 检查响应式布局和控制台错误。

> [!WARNING]
> 浏览器工具可能执行页面导航或提交表单。发送任务前，请确认允许访问的站点和操作范围。

## 审查证据

在收集截图、日志或文本结论前，确认证据确实来自当前分支和运行中的应用。对失败的验证场景进行最小化复现，并要求 Copilot 区分预期行为、已修复问题和仍需人工判断的内容。

## 总结与后续步骤

你已使用 Playwright MCP 为筛选功能收集浏览器验证证据。继续学习[第 7 课：QA 智能体][next-lesson]。

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
