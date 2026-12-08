---
title: "第 6课 - 使用 Playwright MCP验证功能"
description: "在 Copilot CLI中检查或配置 Playwright MCP，并用它在浏览器中探索筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

正如前文强调，编写代码只是工作的一部分，还需要处理数据、外部服务，并允许 Copilot使用其他自动化能力。这正是 MCP服务器发挥作用的地方。MCP服务器让 Copilot能够使用 CLI内置功能之外的工具和服务。

在本课中，你将：

- 了解模型上下文协议（MCP），以及 Copilot CLI如何使用它；
- 如果尚未提供 Playwright MCP服务器，请添加该服务器；
- 要求智能体驱动浏览器并探索筛选功能。

## 场景

虽然单元测试和端到端测试很重要，但验证 UI更新需要实际与 UI交互。你希望让 Copilot像用户一样使用正在开发的网站，以进一步自动化更改流程，并更有把握地确认更新符合预期。

## 什么是模型上下文协议（MCP）？

[模型上下文协议（MCP）][mcp-blog-post]为 AI智能体提供与外部工具和服务通信的方式。借助 MCP，AI智能体可以实时与外部工具和服务通信，从而访问最新信息并代表你执行操作。

这些工具和资源通过 MCP服务器访问，MCP服务器充当 AI智能体与外部工具和服务之间的桥梁。每个 MCP服务器代表 AI智能体可访问的一组不同工具和资源。

常见的 MCP服务器包括：

- **[GitHub MCP服务器][github-mcp]**：提供用于管理 GitHub存储库、议题和拉取请求的 API。
- **[Playwright MCP服务器][playwright-mcp-server]**：使用 Playwright提供浏览器自动化功能。

还有许多其他 MCP服务器可用。GitHub托管 [MCP注册表][mcp-registry]，以提升生态系统的可发现性并促进贡献。

> [!CAUTION]
> 应将 MCP服务器视为项目中的其他依赖项。在使用前，请审查其源代码、验证发布者并考虑安全影响。

## 添加 Playwright MCP服务器

如果尚未提供 Playwright MCP服务器，请添加它，以便 Copilot像用户一样与网站交互。

> [!NOTE]
> 如果 Copilot CLI中已配置 Playwright MCP，请跳过这些设置步骤并继续下一节。

1. 返回 Codespace。
2. 在 Copilot CLI中输入以下命令，打开添加 MCP服务器对话框：

   ```plaintext
   /mcp add
   ```

3. 在名称中输入 `playwright`，然后按 <kbd>Tab</kbd>。
4. 按 <kbd>Enter</kbd>确认服务器类型为 **STDIO**，然后按 <kbd>Tab</kbd>。
5. 在 **Command**对话框中粘贴以下内容：

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. 按 <kbd>Control</kbd>+<kbd>S</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）保存新的 MCP服务器。
7. 按 <kbd>Esc</kbd>退出 MCP对话框。

## 请 Copilot通过 Playwright浏览功能

之前你已手动确认功能符合预期。现在使用 Copilot中的 Playwright MCP服务器执行相同检查！

1. 使用以下提示要求 Copilot使用 Playwright MCP服务器验证功能：

   ```plaintext
   启动应用，并使用 Playwright MCP根据议题和我们的计划检查筛选功能。告诉我哪些可用、哪些不可用，不要进行更改。完成后停止你启动的服务器。
   ```

> [!NOTE]
> 实际上无需告诉 Copilot使用 MCP服务器，因为它通常会自行判断。但既然你知道应使用的工具，适当指引方向也无妨！这有助于获得更一致的结果，并节省一些令牌。

2. 观察 Copilot列出在浏览器中执行的各项步骤，以确认功能正常。
3. 阅读报告并确认一切符合预期。

Copilot会启动服务器、使用 Playwright与网站交互、停止服务器并给出报告。

## 总结和后续步骤

恭喜，你已在 Copilot CLI中使用 Playwright MCP服务器，在真实浏览器中探索功能！回顾一下，你：

- 了解了模型上下文协议（MCP）以及 Copilot CLI如何使用它；
- 在尚未提供时添加了 Playwright MCP服务器；
- 要求智能体驱动浏览器并探索筛选功能。

接下来，[创建 QA自定义智能体][next-lesson]，在专门角色中整合技能和浏览器工具。

## 资源

- [MCP到底是什么，为什么大家都在讨论它？][mcp-blog-post]
- [Microsoft Playwright MCP服务器][playwright-mcp-server]
- [向 Copilot CLI添加 MCP服务器][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
