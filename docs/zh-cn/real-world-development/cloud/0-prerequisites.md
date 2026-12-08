---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot cloud agent 练习前，需要准备好所需环境。你将创建属于自己的 Tailspin Toys 存储库副本，并启动可用于编辑说明文件和审查 cloud agent 工作成果的 [Codespace][codespaces]。

## 设置实验室存储库

要为将要编写的代码创建存储库副本，请从[模板][template-repository]创建实例。新实例包含实验所需的全部文件，你将在完成练习时使用它。

1. 在新浏览器窗口中，导航到 [Tailspin Toys 模板][tailspin-template]。
2. 在实验室存储库页面中选择 **Use this template** 按钮，创建自己的存储库副本，然后选择 **Create a new repository**。

    ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果你在由 GitHub 或 Microsoft 主导的活动中参加研讨会，请遵循导师提供的说明。否则，请在已有 GitHub Copilot 访问权限的组织中创建新存储库。

    ![输入存储库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下所创建存储库的路径（**organization-or-user-name/repository-name**），后续实验中会用到它。

## 创建 Codespace

接下来使用 Codespace 完成实验练习。

[GitHub Codespaces][codespaces] 是一种基于云的开发环境，可直接在浏览器中编写、运行和调试代码。它提供功能完整的集成开发环境，并支持多种编程语言、扩展和工具。

1. 导航到新创建的存储库。
2. 选择绿色的 **Code** 按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 选项卡，然后选择 **+** 按钮创建新的 Codespace。

    ![创建新 Codespace](../../../_images/ex0-create-codespace.png)

创建 Codespace 需要几分钟时间，不过这仍然比手动安装所有服务快得多！你可以利用这段时间探索 GitHub Copilot 的其他功能，我们将在下一部分介绍这些功能。

> [!CAUTION]
> 后续练习中会再次使用此 Codespace。目前请将它保留在浏览器标签页中。

> [!NOTE]
> 本研讨会可在 Codespace 或本地 [dev container][dev-containers] 中运行。两者都能确保环境中已安装全部必要前置条件，确保体验顺畅。如果你希望在本地运行，请在 VS Code 中打开克隆的存储库，并在提示时选择 **Reopen in Container**；VS Code 会构建与 Codespace 相同的开发容器。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 总结

恭喜，你已创建实验室存储库副本！你也已经开始创建 Codespace，后续会在 Copilot cloud agent 协作时使用它。

## 下一步

接下来添加 cloud agent 会遵循的自定义说明。继续阅读[练习 1 - 自定义说明][next-lesson]。

## 资源

- [GitHub Codespaces 概览][codespaces]
- [通过模板创建存储库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
