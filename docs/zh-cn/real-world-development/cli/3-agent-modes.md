---
title: "第 3课 - 智能体模式：计划模式与自动驾驶模式"
description: "使用计划模式统一方案，以自动驾驶模式根据议题实现筛选，并在交互模式中审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们最初在项目中添加了一项小功能。但较大的更改需要更完善的流程。幸运的是，GitHub Copilot CLI可以融入组织现有的工作流，确保以正确方式构建正确的内容。这是若干课中的第一课，你将遵循典型的智能体驱动开发流程：从议题出发生成新功能、确保代码有效、确认功能符合预期，并最终成功合并到项目中。

> [!NOTE]
> 在整个功能工作流中，你将继续使用同一对话和分支。通常，不同文件类型会使用不同分支或 PR；但这里采用了简化方式，以便专注于核心概念。

在本课中，你将：

- 从 GitHub议题启动新的 Copilot对话；
- 在计划模式中明确需求；
- 使用自动驾驶模式实现新功能；
- 审查代码；
- 在转发的浏览器中手动验证功能。

继续此功能时，你还会更新存储库说明、自定义现有的 `quality-checks`技能、添加 MCP验证、创建 QA智能体并创建功能 PR。

## 场景

Tailspin Toys的目录不断扩大，访客需要按类别和发布者筛选游戏。待办事项议题描述了该功能，但在编码前，组合类别筛选等细节需要达成一致。你将使用计划模式解决这些决策，再使用自动驾驶模式授权有界实现。

## 背景

将 AI编码智能体引入开发流程不会改变基本原则；如果说有变化，反而会使这些原则更加重要！大多数开发人员遵循类似流程：

1. 从描述所需工作的议题出发。
2. 制定需要构建的计划。
3. 构建并审查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7. 代码审查通过且持续集成流程成功后，合并代码。

> [!NOTE]
> 具体流程会因团队和组织而异，但大多数流程都是上述主题的变体。

坚持这种标准流程，可确保 AI生成的代码符合既定要求，并经过与手写代码相同的审查过程。

## 对话模式

**对话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd>在模式之间循环切换：

- **Interactive**：你与智能体协作。智能体提出更改，并在继续前等待你的输入。
- **Plan**：智能体首先制定计划，并禁止编辑项目文件。
- **Autopilot**：智能体自主工作，包括编写代码、运行测试并迭代，直至任务完成。

先进入计划模式，审查计划，然后使用自动驾驶模式实现计划。

## 从议题出发

开始筛选工作前，返回 Codespace并确保存储库和终端已准备就绪。

1. 返回 Codespace；如果已停止，请先重启再继续。
2. 确信星级评分 PR已合并。
3. 如果终端未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选工作创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按 <kbd>Tab</kbd>两次打开 **Issues**选项卡。
7. 按 <kbd>A</kbd>显示所有议题。
8. 使用方向键高亮标题为 **Allow users to filter games by category and publisher**的议题。
9. 按 <kbd>C</kbd>将议题添加到提示并返回 **Session**选项卡。

注意提示现在以 `#7`或类似编号开头。`#`用于将 GitHub议题或拉取请求（PR）带入上下文。

## 规划筛选功能

规划给你机会在交给 Copilot之前，确定实现功能或执行任务的方法。对于复杂任务，花一点时间规划始终是好做法。现在切换到计划模式，让 Copilot创建计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>切换到计划模式。确认提示下方的模式指示器显示 **Plan**。
2. 在上一步添加的议题引用后，输入以下提示：

   ```plaintext
   创建实现此功能的计划。
   ```

Copilot会开始构建计划：先探索项目，再确定最佳方案。

3. 过程中，Copilot可能询问筛选能力应如何工作。请根据偏好回答；这里没有唯一正确答案！
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动以审查计划。
6. 如果计划的某部分不符合你的决策，请要求 Copilot修改。

## 批准自动驾驶

计划已编写并审查完毕，现在可以实现它！接下来使用自动驾驶，让 Copilot执行。

自动驾驶允许 Copilot迭代解决问题，直至它认为任务已完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或安装版本中名称相近的选项。
2. 确信提示下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot如何按照既定计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准后可能立即开始实现，因此请先审查计划。如果 Copilot报告缺少依赖项或端口冲突，请先解决环境问题，再将检查视为完成。

## 审查并验证实现

代码生成后，合并前需要像审查其他代码一样审查它。接下来同时审查代码并运行网站，确保一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>进入交互模式。确认模式指示器不再显示 **Plan**或 **Autopilot**。
2. 输入 `/diff`并检查筛选实现和测试。
3. 将结果与议题以及规划时做出的决策进行比较。
4. 代码审查完成后，按 <kbd>Esc</kbd>退出差异视图。
5. 审查项目检查的输出，并要求 Copilot解决所有失败项。

## 浏览新功能

好，代码看起来没问题——但能运行吗？像之前一样启动应用，并通过 Codespaces转发端口打开网站。

1. 请 Copilot启动应用：

   ```plaintext
   启动应用，以便我在浏览器中尝试筛选功能。告诉我 URL，并保持服务器运行。
   ```

2. Codespaces报告端口 `4321`可用时，选择 **Open in Browser**。
3. 尝试类别筛选、发布者筛选，以及在计划中商定的组合筛选。
4. 确信重置和空结果行为符合议题及你的决策。
5. 返回 Codespace，并要求 Copilot停止已启动的开发服务器。

## 总结和后续步骤

你已使用不同对话模式构建并审查功能。在本课中，你：

- 从 GitHub议题启动了新的 Copilot对话；
- 在计划模式中明确了需求；
- 使用自动驾驶模式实现了新功能；
- 审查了代码；
- 在转发的浏览器中手动验证了功能。

接下来深入了解代码生成方式，确保其遵循文档化的实践：[使用自定义说明][next-lesson]。

## 资源

- [GitHub Copilot CLI中的自动驾驶模式][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
