---
title: "练习 2 - 使用 Copilot 智能体模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

对应用进行哪怕最简单的更新，通常也需要修改多个文件并执行测试。作为开发人员，你的工作流通常包括：找到所有必要文件、完成更改、运行测试、调试、找出漏改的文件、再次更新，等等。

这正是 Copilot 智能体模式发挥作用的地方。

Copilot 智能体模式可以在集成开发环境中更自主地工作。它的行为方式与开发人员类似：先探索现有项目结构，再执行必要更新、运行测试等任务，并自动修复发现的错误。接下来探索如何使用智能体模式为网站引入新功能。

> [!NOTE]
> 虽然名称相似，智能体模式和 cloud agent 面向两种不同的使用场景。智能体模式在集成开发环境中执行任务，可快速获得反馈并进行交互。cloud agent 则像团队中的结对编程伙伴一样异步工作，通过议题和拉取请求与你互动。

在本练习中，你将了解：

- Copilot 智能体模式如何探索项目、识别相关文件并协调执行修改；
- GitHub Copilot 智能体模式如何在 UI 和数据层实现新功能；
- 如何在合并到代码库前审查 Copilot 智能体模式生成的更改和测试。

## 场景

随着游戏数量不断增加，你希望允许用户按类别和发布者筛选。上一练习中已经添加了发布者帮助程序，现在将使用 Copilot 智能体模式完成数据层、UI 和测试中的剩余工作。

## 运行 Tailspin Toys 网站

开始更改前，先探索 Tailspin Toys 网站，以了解当前功能。

该网站是面向开发者主题桌游的众筹平台，允许用户列出游戏并显示其详细信息。网站是一个单一 Astro应用，构建时会将页面渲染为静态 HTML。页面直接在 frontmatter中通过 Drizzle ORM 查询本地 SQLite数据库，没有独立后端 API 或客户端 UI 框架。可复用的数据访问帮助程序位于 `src/lib/` 中，交互功能通过使用标准 DOM API 的小范围 Astro `<script>` 添加。

### 启动网站

为方便运行网站，项目提供了 `npm run dev`任务，可启动单个 Astro开发服务器。可按照以下步骤在 GitHub Codespace 中运行：

1. 返回 Codespace。完成上一练习后应已回到 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）在 Codespace 中打开新终端。
3. 为筛选工作创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro开发服务器准备好后，应能看到提示 URL 的横幅，类似：

   ```bash
   🚀 Tailspin Toys 已准备就绪！
      Astro服务器：http://localhost:4321
      按 Ctrl-C 停止。
   ```

> [!NOTE]
> 如果出现对话框提示打开 `http://localhost:4321` 浏览器窗口，请选择 **x**关闭。

5. 在终端中按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），选择 Astro服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 使用 Codespace 时，选择终端中的 localhost链接会自动重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是连接 Codespace 的私有隧道，Web服务器正在其中运行！

### 浏览网站

网站运行后，可以探索其功能。主要功能包括：

- **Home Page**：显示带标题、图片和说明的桌游列表。
- **Game Details Page**：选择游戏后会进入详情页，查看游戏标题、说明、发布者和类别等信息。

## 使用 Copilot 浏览待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 Codespace，打开 Copilot Chat面板并选择 **New Chat**，开始干净的新会话。模式和模型选择因练习而异，相关步骤会在必要位置说明。

网站的初始实现已经可用，但希望通过新功能增强它。先从审查待办事项开始。使用模板设置项目时，会自动创建议题待办事项；请让 GitHub Copilot 显示这些项目。

1. 在 Chat视图的智能体下拉菜单中选择 **Agent**。**Agent** 智能体会自主规划并实现跨文件更改、运行终端命令并调用工具。

   ![显示 Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会作者并不表示偏好某一特定模型。在编写本研讨会时使用的是 Claude Sonnet 4.5，因此说明中包含该模型。我们希望你收到的代码建议相对一致，以确保良好体验。但由于大语言模型具有概率性，收到的建议可能与研讨会中的说明有所不同。这完全正常且符合预期。

> [!NOTE]
> 由于大语言模型具有概率性，Copilot可能使用不同的 MCP命令，但仍应能够完成任务。

3. 将以下提示发送给 Copilot，了解议题待办事项：

   ```plaintext
   请列出我 GitHub 存储库中的待办事项，并根据对用户最有用的程度帮助我确定优先级。
   ```

4. 选择 **Continue**运行列出所有议题的命令。
5. 审查生成的议题列表。

注意 Copilot 会根据它认为对用户最有用的程度，为你对项目进行优先级排序。

## 审查说明文件

开始让智能体生成代码之前，最好审查将用于向 Copilot 提供工作上下文的说明文件。将利用包含向网站添加功能时所需上下文的[用户界面（UI）](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)文件。

1. 在 Codespace 中导航到 `.github/instructions/ui.instructions.md`。
2. 留意为添加功能所提供的总体指导，包括：
   - 架构概览；
   - 组件设计、可测试性和可访问性原则；
   - 指向各种文件类型具体说明文件的链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 说明文件允许引用其他说明文件和项目中的文件。路径相对于说明文件的位置。这有助于复用内容，将复杂说明拆分为更易管理的小块，并提供示例和模板。

## 实现筛选功能

要完成筛选功能，需要对应用进行至少三项更新：

- 在数据层（`src/lib/`）添加或完善剩余筛选逻辑；
- 添加或更新筛选行为测试；
- 更新游戏列表页以引入筛选 UI。

此外，合并代码前需要运行测试并确保通过。Copilot 智能体模式可以执行这些任务！现在添加功能。

1. 可继续在当前 Copilot 对话中操作，也可选择 **New Chat**开始新会话。
2. 选择 **Add Context**、**Instructions**和 **ui**作为说明文件。

   ![选择 UI说明文件示例的截图](../../../_images/ex3-select-instructions-file.png)

3. 确保 Chat视图的智能体下拉菜单中仍选择了 **Agent**。

   ![显示 Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 确保仍为模型选择了 **Claude Sonnet 4.5**。
5. 使用以下提示，要求 Copilot 根据待办事项中的相关议题实现功能：

   ```plaintext
   请根据待办事项中相关 GitHub议题的要求，更新网站以支持按发布者和类别筛选。发布者帮助程序已由上一练习创建，请在完成剩余的数据层、UI 和测试时，根据需要保留并完善它。在完成前确保所有测试均通过。服务器已在运行，无需再次启动。
   ```

6. 观察 Copilot 如何先探索项目、定位与所需功能相关的文件。应能看到它找到数据层帮助程序、UI和测试，然后开始修改文件并运行测试。

   ![显示 Copilot 浏览项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot会执行多项任务，例如探索项目、修改文件和运行测试。根据任务及代码库的复杂程度，这可能需要几分钟。在此过程中，代码编辑器中可能会出现 **Keep** 和 **Undo** 按钮。Copilot 完成后，所有更改都会有对应的 **Keep**或 **Undo**，无需在工作进行时逐一选择。

7. 根据 Copilot的提示，选择 **Continue**运行测试。

   ![显示 Copilot Chat 窗格中询问用户是否确认运行测试的对话框截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 在此过程中可能会出现短暂停顿，甚至看到测试失败。没关系！Copilot会在代码生成和测试之间反复工作，直到完成任务且未检测到错误。

   ![显示包含 Copilot 智能体模式的完整 Chat 会话截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 浏览生成的代码，检查潜在问题。

> [!CAUTION]
> 请记住，审查 Copilot 或任何 AI工具生成的代码始终非常重要。

10. 返回正在运行的网站浏览器，探索新功能！
11. 确信一切正常并已审查代码后，在 Copilot Chat窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！在本练习中，你探索了如何使用 GitHub Copilot 智能体模式为 Tailspin Toys 网站添加新功能，并了解：

- GitHub Copilot 智能体模式如何在 UI 和数据层实现新功能；
- Copilot 智能体模式如何探索项目、识别相关文件并协调执行修改；
- 如何在合并到代码库前审查 Copilot 智能体模式生成的更改和测试。

现在，[使用 Playwright MCP服务器测试功能][next-lesson]并为其创建拉取请求。

### 奖励探索练习——实现分页

随着游戏数量增加，需要启用分页。运用本练习所学技能，提示 Copilot 更新网站以实现分页。代码需要考虑：

- 遵循现有最佳实践，包括使用现有说明文件；
- 确定希望如何实现分页，例如允许用户选择页面大小或将页面大小硬编码；
- 编写提示时，向 Copilot提供所需指导，以按预期方式实现功能；
- 可能需要与 GitHub Copilot持续迭代、请求更改并提供上下文。使用 Copilot时，这是正常工作流程！

## 资源

- [Copilot 询问、编辑和智能体模式：功能及使用场景][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
