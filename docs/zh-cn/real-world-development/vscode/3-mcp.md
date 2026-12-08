---
title: "练习 3 - 使用 Playwright MCP服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：智能体模式][previous-lesson] · [下一课：自定义智能体 →][next-lesson]

你刚刚使用智能体模式构建了筛选功能。创建拉取请求前，应确认它在浏览器中确实可用。无需亲自逐步操作应用，而是可以连接 **Playwright MCP服务器**，让 Copilot 驱动真实浏览器测试功能，然后发布分支并创建 PR。

在本练习中，你将：

- 了解模型上下文协议（MCP）以及 MCP服务器如何通过新工具扩展 Copilot；
- 将 Playwright MCP服务器添加到工作区；
- 要求 Copilot 使用该服务器在浏览器中手动测试筛选功能；
- 发布分支并为筛选工作创建拉取请求。

## 什么是模型上下文协议（MCP）？

智能体模式能够访问编辑器之外的资源时，能力会大幅增强。模型上下文协议（MCP）正是 Copilot 实现这一能力的方式，它为智能体与外部工具和服务通信提供了标准方式。

![展示智能体模式内部工作方式，以及它如何与上下文、大语言模型和工具交互的图，包括 MCP服务器和 VS Code扩展提供的工具](../../../_images/ex1-mcp-diagram.png)

[模型上下文协议（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)为 AI智能体提供与外部工具和服务通信的方式。借助 MCP，AI智能体可以实时与外部工具和服务通信，从而访问最新信息（使用资源）并代表你执行操作（使用工具）。

这些工具和资源通过 MCP服务器访问，MCP服务器充当 AI智能体与外部工具和服务之间的桥梁。MCP服务器负责管理 AI智能体与外部工具（例如现有 API 或 NPM包等本地工具）之间的通信。每个 MCP服务器代表 AI智能体可访问的一组不同工具和资源。

常见的 MCP服务器包括：

- **[GitHub MCP服务器](https://github.com/github/github-mcp-server)**：此服务器提供一组用于管理 GitHub存储库的 API，使 AI智能体能够执行创建新存储库、更新现有存储库以及管理议题和拉取请求等操作。
- **[Playwright MCP服务器](https://github.com/microsoft/playwright-mcp)**：此服务器使用 Playwright提供浏览器自动化功能，使 AI智能体能够导航网页、填写表单和选择按钮等。

还有许多其他 MCP服务器可提供对不同工具和资源的访问。GitHub托管 [MCP 注册表](https://github.com/mcp)，以提升生态系统的可发现性并促进贡献。

> [!CAUTION]
> 从安全角度看，应将 MCP服务器视为项目中的其他依赖项。使用 MCP服务器前，请仔细审查源代码、验证发布者，并考虑安全影响。仅使用可信的 MCP服务器，并谨慎授予敏感资源或操作的访问权限。

## 审查 MCP 配置

`.vscode/mcp.json` 文件配置了此 VS Code工作区中可用的 MCP服务器。

1. 在 Codespace 中打开 `.vscode/mcp.json`。
2. 应能看到已为你配置的 `github`服务器：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

项目模板中已包含此 `github`条目，这也是上一练习中 Copilot 能读取待办事项议题的原因。它使用[远程 GitHub MCP服务器][remote-github-mcp-server]，无需在本地安装；VS Code通过 HTTP连接，Copilot 首次使用其工具时会要求使用 GitHub身份验证。

## 添加 Playwright MCP 服务器

现在添加第二个服务器。[Playwright MCP服务器][playwright-mcp-server]为 Copilot 提供可控制的浏览器，正好可用于测试功能。

1. 在 `.vscode/mcp.json` 中的 `github`旁添加 `playwright`条目，使文件如下：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. 保存文件。

与远程 `github`服务器不同，`playwright`是**本地**服务器：VS Code通过运行 `npx @playwright/mcp@latest` 在你的机器上启动它。`--headless`标志要求 Playwright在无可见窗口的情况下运行浏览器；由于 Codespace没有桌面可显示浏览器，因此这是必需的。

> [!NOTE]
> Tailspin Toys项目已经使用 Playwright进行端到端测试，因此所需浏览器通常已经安装。如果 Copilot稍后报告缺少浏览器，请让它运行 `npx playwright install chromium`，然后重试。

## 启动并信任服务器

VS Code会**按需**启动 MCP服务器：首次需要服务器工具时，VS Code会启动服务器并要求确认是否信任。

1. 在 `.vscode/mcp.json` 中，`playwright`条目上方会出现 **Start**操作。选择它立即启动服务器，并确认配置正确。
2. 如果 VS Code要求确认是否信任服务器，请审查配置并选择信任，以便服务器启动。

手动启动是可选的；如果跳过此步骤，下一步 Copilot 首次需要其工具时，VS Code会启动服务器并提示确认信任。

## 测试筛选功能

[Playwright MCP服务器][playwright-mcp-server]为 Copilot 提供可操控的真实浏览器。无需亲自浏览应用检查工作成果，智能体可以打开页面、导航、应用筛选并读取结果；也可以总结所见。这是在不离开对话的情况下确认功能符合预期的最快方式。

在底层，Playwright MCP服务器读取页面的[无障碍树][playwright-mcp-server]，而不是依赖截图。这意味着智能体会像辅助技术一样，根据结构化、带标签的元素（按钮、链接、列表项）进行推理，因此一次快速功能检查同时也是轻量级无障碍检查。

服务器已连接且应用正在运行后，请 Copilot 运行刚实现的筛选功能：

```text
使用 Playwright MCP服务器，在浏览器中打开运行中的应用 http://localhost:4321，并验证新的游戏筛选功能：

1. 前往游戏页面，并记录列出的游戏数量。
2. 应用类别筛选，并确认列表只更新为该类别中的游戏。
3. 清除筛选，再应用发布者筛选，并确认列表更新为该发布者的游戏。
4. 同时应用类别和发布者筛选，并确认结果同时符合两个筛选条件。

报告每一步观察到的情况，并指出任何不符合预期的行为。
```

Copilot会通过 Playwright MCP服务器启动浏览器，逐步执行，并报告发现。请将其总结与议题中的验收标准进行对比；如果发现问题，请提出后续问题或将修复任务发回，修复代码后再创建拉取请求。

> [!NOTE]
> 此测试要求应用在 `http://localhost:4321`运行。如果已停止开发服务器，请在发送提示前重新启动。Copilot 首次使用 Playwright MCP服务器时可能需要下载浏览器；如果报告缺少浏览器，请让它运行 `npx playwright install chromium`，然后重试。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## 发布分支并创建拉取请求

确认功能正常后，即可创建拉取请求（PR），供团队审查。首先发布 `filtering-vscode`分支。

1. 在 Codespace 中导航到 **Source Control**面板，并审查 Copilot 所做的更改。
2. 选择 **+**图标暂存更改。
3. 使用 **Sparkle**按钮生成提交消息。

   ![显示已更改内容的 Source Control面板截图](../../../_images/ex3-source-control-changes.png)

4. 选择 **Publish**将分支推送到存储库。

## 创建拉取请求

创建拉取请求的方法有多种，包括通过 github.com 或 GitHub命令行界面（CLI）。由于已经在使用 GitHub Copilot，可让它代为创建 PR；它会找到相关议题，并创建与议题关联的 PR。

1. 导航到 Copilot Chat面板并选择 **New Chat**，开始新会话。
2. 确保智能体下拉菜单中选择了 **Agent**，以便 Copilot 使用 GitHub工具。
3. 要求 Copilot为你创建 PR：

   ```plaintext
   在存储库中查找与按类别和发布者筛选相关的议题。为当前分支创建新的拉取请求，并将它与正确议题关联。
   ```

4. 根据需要选择 **Continue**，允许 Copilot执行收集信息和操作所需的任务。首次使用 GitHub工具时，可能会提示你使用 GitHub进行身份验证；按照提示授权即可。
5. 注意 Copilot 如何搜索议题、找到正确议题并创建 PR。
6. 选择 Copilot生成的链接审查拉取请求，但请**暂时不要合并**。

## 总结和后续步骤

恭喜！在本练习中，你：

- 了解了模型上下文协议（MCP）以及 MCP服务器如何通过新工具扩展 Copilot；
- 将 Playwright MCP服务器添加到工作区；
- 使用它在浏览器中手动测试筛选功能，再交付工作；
- 发布分支并为筛选工作创建拉取请求。

你使用 MCP服务器*测试*了功能，但 MCP只是扩展 Copilot的方法之一。接下来，[创建自定义智能体][next-lesson]，简化可访问性审查等专注任务。

## 资源

- [MCP到底是什么，为什么大家都在讨论它？][mcp-blog-post]
- [Microsoft Playwright MCP服务器][playwright-mcp-server]
- [GitHub MCP服务器][github-mcp-server]
- [GitHub MCP 注册表][mcp-registry]
- [VS Code中的 MCP服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
