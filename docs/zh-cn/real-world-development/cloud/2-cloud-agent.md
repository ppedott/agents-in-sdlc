---
title: "练习 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

很少有组织不会受到技术债务困扰。这可能是尚未解决的安全议题、需要更新的旧版代码，或由于没有时间实现而长期搁置在待办事项中的功能请求。GitHub Copilot cloud agent 可以执行更新代码和添加功能等任务，并且以自主方式工作。智能体完成工作后，会生成一个供人工开发人员审查的草稿 PR。这可以卸载繁琐任务、加快开发进程，并让开发人员专注于更宏观的事项。

你将通过 Copilot cloud agent 探索以下内容：

- 自定义生成代码的环境；
- 确保操作安全执行；
- 清晰界定议题范围的重要性；
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 希望处理一些技术债务。最初受聘创建网站第一版的承包商留下的文档状态并不理想——直白地说，文档几乎完全缺失。作为第一步，他们希望为应用程序中的所有导出函数添加 TSDoc 文档注释。

此外，设计团队已准备好改进游戏发现体验。他们希望每个游戏的详情页显示相关游戏，即同一类别中的其他游戏标题，以便用户继续浏览。他们暂时不需要完善的实现，只需要一个可用于用户体验验收测试的可用版本。这是一个阻碍因素，但目前还有其他优先级更高的议题。

以上都是可以很快被延后的任务，非常适合分配给 Copilot cloud agent。Copilot cloud agent 可异步处理这些任务，让开发人员专注于其他工作，并在稍后审查 Copilot 的成果，确认结果符合预期。

## 介绍 GitHub Copilot cloud agent

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) 可以在后台执行任务，方式与人类开发人员十分相似。与和人类开发人员协作一样，可以通过多种方式使用智能体，包括[将 GitHub议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求以跟踪进度、设置环境并开始处理任务。可以在其执行过程中或完成后查看 Copilot 的会话。解决方案准备好供你审查时，Copilot 会在拉取请求中提及你。

## 清晰界定说明范围的重要性

GitHub Copilot 中没有魔法，不能跳过思考环节。即使看似直接的操作，在深入细节后也会涉及复杂性，因此[在为 Copilot cloud agent 界定任务范围时应保持谨慎][cloud-agent-best-practices]。可以把它当作 AI结对编程伙伴：分阶段工作、学习、实验，并在过程中调整。引入生成式 AI 后，软件开发的基本原则不会改变。

## 本存储库中的自定义说明

之前的练习介绍了自定义说明以及它们如何引导 Copilot。如果你已完成自定义说明动手练习，就会看到 `.github/copilot-instructions.md` 的实际效果；如果没有，现在可以快速查看。在将工作分配给 Copilot cloud agent 前，以只读方式查看此存储库中的说明文件，以便稍后发现其效果。

在存储库的 GitHub Web UI 或已运行的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md`：审查 **Code standards** 部分，特别是 TypeScript 约定和 TSDoc 文档注释相关要求。
- `.github/instructions/unit-tests.instructions.md`：注意将说明作用域限定到 `**/*.test.ts` 文件的 `applyTo` frontmatter。

下一节将 `Code lacks documentation`议题分配给 cloud agent 时，请在生成的拉取请求中留意 TSDoc 文档注释、TypeScript 约定和注释标题；这些内容来自上述说明文件。稍后审查 PR 时会再次说明。

## 为 Copilot cloud agent 设置开发环境

无论参与者是谁，编写代码通常都需要特定环境和若干设置脚本，以确保环境处于良好状态。将任务分配给执行方式类似软件工程师的 Copilot 时也不例外。

cloud agent 在执行任务时使用 [GitHub Actions][github-actions] 构建环境。可以通过创建[专用设置工作流][setup-workflow]来自定义环境。该工作流配置在 `.github/workflows/copilot-setup-steps.yml` 中，会在智能体开始工作前运行，以确保它能够访问所需的开发工具和依赖项。本实验已经提前配置了工作流，从而简化实验流程并创造学习机会。工作流确保 Copilot 能访问 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及用于此单一 Astro 应用的迁移和种子数据 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你从存储库的“Actions”选项卡测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限设置为执行*你的步骤*所需的最低权限。Copilot 会获得专用令牌用于操作。
    permissions:
      # 如果需要在设置步骤中克隆存储库，例如安装依赖项，则需要 `contents: read` 权限。如果设置步骤不克隆存储库，步骤完成后 Copilot 会自动完成克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现在使用 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，使构建和测试拥有数据。
      - name: Set up the database
        run: npm run db:setup
```

它看起来与其他 GitHub 工作流文件相同，但有几个关键点：

- 工作流只包含名为 `copilot-setup-steps` 的一个任务。Copilot 开始处理拉取请求前，GitHub Actions 会先执行此任务。
- 注意 `workflow_dispatch`触发器；它允许你从存储库的 **Actions** 选项卡手动运行工作流。这对于测试工作流能否成功运行很有用，不必等待 Copilot 运行它。

## 添加文档

虽然每个人都理解文档的重要性，但大多数项目要么文档过时，要么完全缺失。这类技术债务通常得不到处理，会降低生产力，使代码库更难维护，也让新开发人员更难加入团队。幸运的是，Copilot 擅长生成文档，这正是适合分配给 Copilot cloud agent 的议题。它会在后台生成所需文档。在后续练习中，你会回来审查其工作成果。

1. 在新的浏览器标签页中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 创建新议题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    我们的组织要求：在有帮助时，函数和方法应包含 TSDoc 文档注释。不幸的是，近期更新未遵循此标准。我们需要更新现有代码，确保能够阐明行为的地方包含文档注释。
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

  ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

  ![Copilot 分配详情](../../../_images/ex4-assign-copilot-details.png)

10. 选择 **Pull Requests** 选项卡。
11. 打开新生成的拉取请求（PR）；标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中没有新 PR，请稍等片刻并刷新浏览器窗口。
12. 几分钟后，应该能看到 Copilot 已创建待办事项列表。

> [!NOTE]
> Copilot 在 PR 中显示待办事项列表可能需要几分钟。Copilot 正在创建环境（运行前述工作流）、分析项目，并确定解决问题的最佳方案。

13. 审查列表及计划完成的任务。
14. 向下滚动拉取请求时间线，应该能看到 Copilot 已开始处理议题的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 如果看不到更新后的指示器，可能需要刷新窗口。

16. 注意可以滚动查看实时会话，并了解 Copilot 如何解决问题，包括探索代码、理解当前状态、暂停思考并决定合适方案，以及创建代码。

这可能需要几分钟。Copilot cloud agent 的主要目标之一是异步执行任务，让你可以专注于其他工作。接下来可以利用这一特性：先分配另一个任务给 Copilot cloud agent，再转而编写代码，为应用添加功能。

## 将相关游戏添加到游戏详情页

如前所述，Copilot cloud agent 的主要优势之一是可以分工；你专注于一组任务时，它可以专注于另一组任务。为设计团队添加相关游戏部分可能不会花费太久，但节省出的时间仍可用于其他任务。现在将其分配给 Copilot cloud agent！

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为：`Show related games on the game details page`
6. 将 **Description** 设置为：

    ```markdown
    我们希望通过在每个游戏的详情页显示相关游戏，帮助用户发现更多游戏。设计团队希望探索用户体验并进行验收测试。我们的要求如下：

   - 在 `src/lib/` 中添加一个数据访问帮助程序，返回与指定游戏类别相同但排除该游戏本身的其他游戏
   - 在使用该帮助程序的游戏详情页中显示“Related games”部分
   - 处理游戏没有相关游戏的情况
   - 为新帮助程序创建单元测试
   - 创建 PR 前确保所有测试通过
   ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

  ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

不久后，应该会在议题的第一条评论中看到一组 👀，表示 Copilot 正在处理！

![Copilot 使用眼睛表情表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在勤勉地处理第二个请求！Copilot cloud agent 的工作方式与软件工程师类似，因此无需持续监控，完成后再审查即可。接下来将注意力转向创建和使用自定义智能体。

## 总结和后续步骤

本课程介绍了 [GitHub Copilot cloud agent][copilot-agents]。使用 cloud agent 时，可以将议题异步分配给 Copilot。可以借助 Copilot 处理技术债务、开发新功能，或协助将代码从一个框架迁移到另一个框架。

你探索了以下概念：

- 自定义用于生成代码的环境；
- 确保操作安全执行；
- 清晰界定议题范围的重要性；
- 将议题分配给 Copilot。

cloud agent 正在后台勤勉工作，现在可以转向创建和使用自定义智能体。[Copilot cloud agent 也可以使用 MCP服务器][cloud-agent-mcp]，并可使用前面课程中已探索的自定义说明。

## 资源

- [关于 Copilot cloud agent][copilot-agents]
- [将 GitHub议题分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
