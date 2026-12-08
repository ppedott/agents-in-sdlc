---
title: "第 2课 - 添加星级评分：快速完成的改进"
description: "使用 Copilot CLI 对游戏卡片进行小幅修改，在转发的浏览器中审查，并作为第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

现在你已安装 Copilot CLI，并尝试过一次对话，可以开始对项目进行第一次修改。改动保持在较小范围：游戏数据中已有星级评分，但主页的游戏卡片尚未显示。你将要求智能体显示该评分、审查更改，并将其作为第一个拉取请求合并。

在本课中，你将：

- 在功能分支上开始一次聚焦的 Copilot对话；
- 要求智能体对项目进行小幅修改；
- 使用 `/diff`审查更改；
- 运行应用，在转发的浏览器中确认更改；
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys中的每款游戏都可以包含星级评分，该评分已显示在游戏详情页上。但主页的游戏卡片只显示标题、类别、发布者和说明。作为热身练习，你将让智能体在每张卡片上显示现有评分；这是一项微小且自包含的修改，非常适合第一次会话。

## 对话的组成

**对话**是你使用 Copilot CLI处理任务的地方。与 Copilot应用不同，普通 CLI对话使用终端中当前检出的存储库和 Git分支，不会创建专用工作树。保存的对话可以让你稍后返回同一讨论，而文件和分支仍是磁盘上的普通 Git状态。

在一次对话中会看到三类内容：你的提示和智能体的响应、智能体探索和编辑文件时的工具活动，以及可通过 `/diff`检查的更改。

## 开始对话并请求更改

现在开始新对话，实现这个功能。

1. 返回 Codespace。
2. 如果终端尚未处于打开状态，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果 Copilot 尚未打开，请运行以下命令启动：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new`并按 <kbd>Enter</kbd>，确保已启动新会话。
5. 使用以下提示请求更改：

   ```plaintext
   在列表页的游戏卡片中，显示每款游戏的 starRating（满分为 5）。如果评分为 null，则显示“No rating yet”。保持卡片布局不变，添加测试，并运行相关检查。
   ```

Copilot会探索项目、定位用于显示游戏详情的文件，并创建必要代码。你现在已使用 Copilot CLI添加了新功能！

## 审查差异

即使是小改动，合并前也应审查所有 AI生成的更改。接下来直接在 Copilot CLI中检查更改。

1. 输入 `/diff`并检查每个已更改的文件。
2. 确信评分存在时，游戏卡片会显示数值评分；`starRating`为 `null`时，会显示 `No rating yet`。
3. 确信测试覆盖了两种状态。
4. 审查 Copilot运行的检查结果，并要求它修复任何失败项。
5. 审查完成后，按 <kbd>Esc</kbd>退出差异界面。

> [!NOTE]
> 与所有生成式 AI工具一样，Copilot具有概率性而非确定性，具体代码可能有所不同。应审查行为，而不是期待一种完全相同的实现。

## 检查更改

当然，不能只阅读代码就认为它能正常工作。接下来让 Copilot启动网站，以便在 Codespaces转发的浏览器中检查更新后的用户界面（UI）。

1. 请 Copilot启动应用：

   ```plaintext
   启动应用，以便我在浏览器中检查星级评分更改。告诉我 URL，并保持服务器运行。
   ```

2. Codespaces报告端口 `4321`可用时，选择 **Open in Browser**。
3. 确认游戏卡片以满分为五的方式显示评分。
4. 返回 Copilot，并要求它停止已启动的服务器：

   ```plaintext
   停止你启动的开发服务器。
   ```

## 创建并合并第一个拉取请求

现在已完成该功能！接下来创建拉取请求（PR），将新代码合并到项目中。

1. 请默认智能体提交更改：

   ```plaintext
   使用合适的提交消息提交已审查的星级评分更改。
   ```

2. 输入 `/pr create`。Copilot CLI创建 PR时会推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），选择 Copilot CLI显示的 URL，打开 PR。
4. 审查已更改的文件和检查结果。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace，并使用 `/exit`退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

恭喜！你已使用 GitHub Copilot CLI交付第一个更改！具体来说，你：

- 在功能分支上开始了一次聚焦的 Copilot对话；
- 指示智能体对游戏卡片进行小幅修改；
- 使用 `/diff`审查更改；
- 运行应用，在转发的浏览器中确认星级评分；
- 创建并合并了第一个拉取请求。

接下来，[从筛选议题出发，并使用计划模式和自动驾驶模式][next-lesson]构建更大功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
