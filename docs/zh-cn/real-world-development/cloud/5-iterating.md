---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作成果

在本实验中，你使用 GitHub Copilot 完成了若干任务，目的都是改善用户体验并添加功能。你要求 Copilot 为代码添加文档，为设计团队构建相关游戏功能，并实现高对比度和浅色模式切换等可访问性功能。接下来探索代码更改，并在必要时向 Copilot 提供反馈以改进成果。

### 场景

正如此前多次强调的，引入生成式 AI 不会改变软件设计和 DevOps 的基本原则。始终应审查生成的代码，并遵循常规 DevOps 流程。基于此，在向团队的其余成员开启审查之前，先一起审查 GitHub Copilot 关于文档、相关游戏功能和可访问性功能的建议。

## 安全性与 GitHub Copilot cloud agent

由于 Copilot cloud agent 异步且无人值守地执行任务，系统设置了特定安全限制以确保安全：

- Copilot 对存储库只有读取权限，只能对用于代码修改的分支拥有写入权限。
- cloud agent 在 GitHub Actions 中运行，并创建独立、临时的环境来工作。
- 运行任何 GitHub Actions 工作流前，都需要人工批准。
- [默认情况下，对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP服务器。

## 审查生成的文档

先探索 GitHub Copilot cloud agent生成的第一个拉取请求（PR），即向代码中添加文档。此任务使用 GitHub.com 上的标准 PR界面完成。

> [!NOTE]
> 探索 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这**属于预期行为**，因为 Copilot 默认只能有限访问外部资源，包括调用外部 MCP服务器。如有需要，可[为 Copilot cloud agent 自定义或禁用防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests** 打开拉取请求列表。
3. 打开标题类似于 **Add missing documentation** 或更明确描述的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求会带有 **[WIP]** 标记。若如此，请等待 Copilot 完成工作。这可能需要几分钟，你可以休息片刻或回顾已学到的内容。

4. 拉取请求准备好后，选择 **Files changed**选项卡并审查更改。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 浏览新更新的代码，其中包括新建的 TSDoc 文档注释和其他文档。具体更改会有所不同。

    浏览更改时，请留意 TSDoc 文档注释、TypeScript 约定和注释标题。这些内容来自你在练习 2 开始时审查的自定义说明文件。

6. 审查更新并确认结果符合预期后，返回 **Conversation**选项卡并向下滚动。
7. 应能看到某些工作流正在等待批准的提示。
8. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 应能看到工作流在拉取请求的检查区域排队运行。正常情况下，单个 Astro 应用的项目检查会通过。此过程可能需要几分钟。

## 向 GitHub Copilot 请求更改

与 PR 中的 Copilot 协作并非单向流程。你也可以像提及团队其他成员一样，在拉取请求的评论中标记 Copilot，或者在代码行内添加评论。Copilot 会看到这些评论并触发新的会话来处理。由于结果具有不确定性，本课程不会规定必须请求 Copilot 做什么。可请求的更新示例包括：

- 在每个代码文件顶部添加注释标题，简要说明文件用途。
- 在 TypeScript 和 Astro 文件中添加 TSDoc 文档注释。
- 创建 README，描述 Astro 应用的结构。

1. 添加评论，请求更改生成的文档，并像提及普通用户一样标记 **@copilot**。可使用上述建议之一，也可提出你希望在代码库中看到的其他文档改进。
2. 选择 **View Session** 查看 Copilot 执行工作。注意 Copilot 如何启动新会话来进行更新。
3. 可选择 **Back to pull request** 返回拉取请求。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，应能在拉取请求中看到新的提交。
5. 选择 **Files changed**选项卡审查更改。

可继续迭代，直到满意为止。满意后，可将 PR 从草稿状态转换为准备审查状态，并合并到 `main` 分支。

![将 PR 转为准备审查状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

回到 Copilot 为解决在游戏详情页显示相关游戏议题而生成的 PR。

1. 在 GitHub.com 中返回你的存储库。
2. 选择 **Pull Requests**选项卡。
3. 选择标题类似于 **Show related games on the game details page** 或更完善的 PR。
4. 选择 **Files changed**选项卡审查其生成的代码。
5. 审查更新并确认结果符合预期后，返回 **Conversation**选项卡并向下滚动。
6. 应能看到某些工作流正在等待批准的提示。
7. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. 应能看到工作流在拉取请求的检查区域排队运行。正常情况下，单个 Astro 应用的项目检查会通过。此过程可能需要几分钟。
9. **可选：**可在 Codespace 中切换到此分支，对相关游戏功能进行手动测试。导航到 Codespace，打开终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已构建相关游戏功能！与之前一样，可以与 Copilot cloud agent 持续迭代并请求更新。例如，可能希望 Copilot 调整显示的相关游戏数量，或确保添加注释标题和 TSDoc 文档注释（请记住，此任务是在更新自定义说明**之前**分配的！）。与之前一样，可以在 **Conversation**选项卡中添加新评论来提出请求，Copilot 会看到评论并启动新的会话。

## 审查可访问性功能

最后，审查使用自定义可访问性智能体实现的可访问性功能。此 PR 应包含你在练习 3 中分配的高对比度模式，以及在练习 4 的任务控制中心中请求的浅色模式。

1. 在 GitHub.com 中返回你的存储库。
2. 选择 **Pull Requests**选项卡。
3. 选择标题类似于 **Add high contrast mode to website** 或更完善的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求会带有 **[WIP]** 标记。若如此，请等待 Copilot 完成工作，这可能需要几分钟。

4. 选择 **Files changed**选项卡审查其生成的代码。
5. 审查实现时，特别留意：
   - 用于在模式之间切换的切换 UI组件；
   - 使用本地存储保存用户偏好；
   - 高对比度和浅色模式的 CSS 或样式更改；
   - 可访问性属性（ARIA 标签、键盘导航等）；
   - 管理模式切换的 JavaScript/TypeScript代码。

6. 审查更新并确认结果符合预期后，返回 **Conversation**选项卡并向下滚动。
7. 应能看到某些工作流正在等待批准的提示。
8. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 应能看到工作流在拉取请求的检查区域排队运行。正常情况下，单个 Astro 应用的项目检查会通过。此过程可能需要几分钟。
10. **可选：**可在 Codespace 中切换到此分支，手动测试可访问性功能。导航到 Codespace，打开终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，并在浏览器中测试高对比度和浅色模式切换，确认功能符合预期且在页面重新加载后仍保持设置。

注意自定义可访问性智能体如何引导 Copilot 遵循可访问性最佳实践实现这些功能。如果发现可访问性问题或改进空间，可像之前的 PR一样，在评论中标记 **@copilot** 请求更新。

## 可选练习——继续委派

如果能将真实的待办事项交给 cloud agent 并将注意力转向其他工作，cloud agent 的效果最佳。为了养成此习惯，可再为存储库创建一些议题并分配给 Copilot。示例包括：

- 在游戏详情页创建支持者兴趣表单；
- 为游戏列表页实现分页；
- 为数据访问帮助程序添加输入验证和错误处理。

## 总结

你已完成 cloud agent 工作环境。在这些课程中，你：

- **检查了此存储库附带的自定义说明文件**，以便稍后观察其对 cloud agent 输出的影响。
- **将议题分配给 Copilot cloud agent**，并观察它设置环境、制定计划并异步执行。
- **创建并使用了可访问性自定义智能体**，添加高对比度和浅色模式切换。
- **将 Copilot 智能体页面用作任务控制中心**，在可访问性会话进行中监控并引导会话。
- **审查并迭代 cloud agent 的拉取请求**，通过标记 `@copilot` 请求更改并批准工作流。

## 审查和后续步骤

你已完成 cloud agent 工作环境。若想继续探索，其他工作环境可以补充这里练习的内容：

- 🖥️ **[VS Code 工作环境](../../vscode/)**：在集成开发环境中直接探索 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 工作环境](../../cli/)**：在终端中交付两个经过审查的更改，使用计划模式和自动驾驶模式、智能体技能、专门的 QA智能体、Playwright MCP，以及可选的 `/delegate` 桥接回 cloud agent。

在自己的存储库中，可尝试以下后续想法：

- 将重构或测试覆盖率议题分配给 cloud agent；
- 为其他领域创建自定义智能体；
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub议题分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot cloud agent 防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
