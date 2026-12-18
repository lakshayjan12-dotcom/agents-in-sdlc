---
title: "练习 3 - 使用 Playwright MCP"
description: "连接 Playwright MCP 服务器，在浏览器中测试筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

通过模型上下文协议（MCP），VS Code 中的 Copilot 可以连接 Playwright 等外部工具。

## 配置 MCP

1. 打开 VS Code 的 MCP 配置或扩展视图。
2. 添加 Playwright MCP 服务器。
3. 启动服务器并确认 Copilot 可以发现相应工具。
4. 审查浏览器操作所需权限。

## 在浏览器中验证

要求 Copilot 使用 Playwright：

- 打开筛选页面。
- 按类别筛选。
- 按发行商筛选。
- 同时组合筛选。
- 清除筛选并确认完整列表恢复。
- 检查控制台错误和响应式布局。

要求智能体报告证据来源，并区分已验证行为与仍需人工确认的内容。

> [!IMPORTANT]
> 浏览器工具可能执行导航或提交操作。发送任务前确认目标 URL 和操作范围。

## 下一步

继续学习[练习 4：自定义智能体][next-lesson]。

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
