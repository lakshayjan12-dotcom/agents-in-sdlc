---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot 云智能体练习前，需要准备 Tailspin Toys 存储库副本以及用于审查智能体工作的环境。

## 设置实验存储库

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 选择 **Use this template**，再选择 **Create a new repository**。

   ![使用模板按钮](../../../_images/ex0-use-template.png)

3. 如工作坊由 GitHub 或 Microsoft 活动主持，请遵循主持人的说明。否则，请在可使用 GitHub Copilot 的组织中创建存储库。

   ![填写存储库模板设置](../../../_images/ex0-repository-settings.png)

4. 记录创建的存储库路径（`organization-or-user-name/repository-name`），后续练习会用到。

## 创建 codespace

使用 [GitHub Codespaces][codespaces] 完成实验练习。Codespace 是在浏览器中运行的云开发环境，可直接编写、运行和调试代码。

1. 打开新建的存储库。
2. 选择绿色的 **Code** 按钮。
3. 选择 **Codespaces**，再选择 **+** 创建 codespace。

   ![创建新 codespace 按钮](../../../_images/ex0-code-button.png)

创建 codespace 可能需要几分钟。

> [!CAUTION]
> 后续练习会继续使用此 codespace，请先保留当前浏览器标签页。

> [!NOTE]
> 本工作坊可在 codespace 或本地[开发容器][dev-containers]中运行。两者都会预装所需环境。

## 总结

你已经创建了实验存储库副本，并开始创建 codespace。下一课将添加云智能体遵循的自定义指令。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[next-lesson]: ../1-custom-instructions/
