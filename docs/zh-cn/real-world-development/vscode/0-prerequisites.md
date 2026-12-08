---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 VS Code 练习前，需要准备好所需环境。你将创建自己的 Tailspin Toys 存储库副本，启动用于工作的 [Codespace][codespaces]，并确认编辑器中的 GitHub Copilot Chat 已正常运行。

## 设置实验室存储库

要为将要编写的代码创建存储库副本，请从[模板][template-repository]创建实例。新实例包含实验所需的全部文件，你将在完成练习时使用它。

1. 在新浏览器窗口中，导航到 [Tailspin Toys 模板][tailspin-template]。
2. 在实验室存储库页面中选择 **Use this template** 按钮，创建自己的存储库副本，然后选择 **Create a new repository**。

    ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果你在由 GitHub 或 Microsoft 主导的活动中参加研讨会，请遵循导师提供的说明。否则，请在已有 GitHub Copilot 访问权限的组织中创建新存储库。

    ![输入存储库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下所创建存储库的路径（**organization-or-user-name/repository-name**），后续实验中会用到它。

> [!NOTE]
> **待办事项已准备好**
>
> 从模板创建存储库时，会自动创建一组 GitHub议题待办事项。整个研讨会都会使用这些议题，无需自行创建。

## 创建 Codespace

接下来使用 Codespace 完成实验练习。

[GitHub Codespaces][codespaces] 是一种基于云的开发环境，可直接在浏览器中编写、运行和调试代码。它提供功能完整的集成开发环境，并支持多种编程语言、扩展和工具。

1. 导航到新创建的存储库。
2. 选择绿色的 **Code** 按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces**选项卡，然后选择 **+** 按钮创建新的 Codespace。

    ![创建新的 Codespace](../../../_images/ex0-create-codespace.png)

创建 Codespace 需要几分钟，不过这仍然比手动安装所有服务快得多！你可以利用这段时间探索 GitHub Copilot 的其他功能，下一部分会介绍这些功能。

> [!CAUTION]
> 后续练习中会再次使用此 Codespace。目前请将它保留在浏览器标签页中。

> [!NOTE]
> 本研讨会可在 Codespace 或本地 [dev container][dev-containers] 中运行。两者都会确保环境中已安装全部必要前置条件，提供顺畅的体验。如果希望在本地运行，请在 VS Code 中打开克隆的存储库，并在提示时选择 **Reopen in Container**；VS Code 会构建与 Codespace 相同的开发容器。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 使用 GitHub Copilot Chat 和智能体模式

要访问 GitHub Copilot Chat 智能体模式，需要在集成开发环境中安装 GitHub Copilot Chat 扩展。如果使用 GitHub Codespace，通常已经安装该扩展。

> [!TIP]
> 如果尚未安装 GitHub Copilot Chat扩展，可以[从 Visual Studio Code Marketplace 安装][copilot-chat-extension]。也可以在 Visual Studio Code 中打开扩展视图，搜索 **GitHub Copilot Chat**，然后选择 **Install**。

安装扩展后，可能需要使用 GitHub 账户进行身份验证。

1. 返回 Codespace。
2. 如果编辑器右侧未显示 Copilot Chat，请选择 Codespace 顶部的 **Copilot Chat**图标。
3. 在 Copilot Chat 窗口中输入类似 "Hello world" 的消息并按 Enter。此操作应会激活 Copilot Chat。
4. 如果尚未完成身份验证，系统会提示登录 GitHub 账户。按照说明完成身份验证。

    ![Copilot Chat 身份验证提示示例](../../../_images/ex1-copilot-authentication.png)

5. 身份验证完成后，应能看到 Copilot Chat 窗口。

## 总结

恭喜，你已创建实验室存储库副本！你也已开始创建 Codespace，后续编写代码时会使用它。

## 下一步

现在让 Copilot 开始工作。继续阅读[练习 1 - 自定义说明][next-lesson]，向 Copilot 传授项目约定。

## 资源

- [GitHub Codespaces 概览][codespaces]
- [通过模板创建存储库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
