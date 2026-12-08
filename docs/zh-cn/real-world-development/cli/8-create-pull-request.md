---
title: "第 8课 - 创建并合并功能 PR"
description: "一起审查筛选功能、说明、技能更新、QA配置和测试，然后创建 PR并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选实现、说明更新、技能更新、质量保证（QA）配置和测试都保存在同一个分支上。现在将一起审查这些内容并创建拉取请求。星级评分拉取请求（PR）由你亲自合并；这一次将允许 **Agent Merge**管理流程。

> [!NOTE]
> 通常应将功能、说明更新、技能更新和 QA智能体拆分为多个独立 PR。为简化研讨会，本课程将完整筛选和质量工作流放在同一个对话和分支中，所有工作都进入此 PR。

在本课中，你将：

- 了解 Agent Merge及其如何自动化合并生命周期；
- 检查完整功能更改和验证证据；
- 创建筛选 PR；
- 在审查并确认准备就绪后启用 Agent Merge。

## 场景

在筛选工作流中，你使用 Copilot规划、实现并验证功能。Tailspin Toys希望自动化剩余的 PR工作，同时将合并授权保留在开发人员手中。

## 介绍 Agent Merge

**Agent Merge**自动执行合并拉取请求所需的剩余工作。启用后，Copilot会处理阻塞 PR的事项，包括修复失败的持续集成（CI）检查、响应审查评论并在需要时变基，然后在存储库允许的情况下启用 GitHub自动合并。

到目前为止，你一直亲自选择 **Merge pull request**。Agent Merge可以承担此职责。启用 Agent Merge前，应审查工作并确认它已准备就绪。

## 使用 Agent Merge管理 PR

所有代码已创建完毕，接下来一起审查、创建 PR，并让 Agent Merge管理流程的其余部分。

1. 返回 Codespace。
2. 输入 `/agent`打开智能体对话框。
3. 从选项列表中选择 **Default**并按 <kbd>Enter</kbd>。
4. 使用命令 `/pr create`创建新 PR。
5. 使用 `/pr agentmerge`激活 agent merge。
6. Copilot会监控 PR上的持续集成流程。所有流程成功后，它会执行合并。
7. 确信能看到 Copilot类似于“PR #14 was squash-merged successfully”的消息。

> [!IMPORTANT]
> Agent Merge不会绕过必需审批、分支保护、合并队列、存储库设置或缺失的权限。如果受到阻止，请阅读报告原因，并在存储库允许时手动完成已审查的合并。

## 总结和后续步骤

你已自动化开发流程中的若干环节，包括生成代码、测试与验证代码，以及现在的拉取请求流程。你：

- 了解了 Agent Merge及其如何自动化合并生命周期；
- 检查了完整功能更改和验证证据；
- 创建了筛选 PR；
- 在审查后启用 Agent Merge，并确认 PR已合并。

接下来，[探索更多实用的 Copilot CLI斜杠命令][next-lesson]，用于上下文、模型、共享和可选的云委派。

## 资源

- [使用 Copilot CLI管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
