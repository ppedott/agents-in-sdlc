---
slug: zh-cn/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** 可以让 GitHub Copilot 在云中异步工作。你可以在 GitHub 上分配任务，cloud agent 会在后台接手任务，包括探索存储库、修改代码并创建拉取请求，同时你可以做其他事情。

完成这些练习后，你会添加 cloud agent 会遵循的自定义说明，分配 GitHub 议题并让它实现任务。你还会审查并使用自定义智能体来调整其工作方式，在智能体仪表板中监控并引导会话，最后审查其拉取请求并根据结果进行迭代。

## 练习

| 练习 | 主题 | 说明 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建存储库和 Codespace |
| [1. 自定义说明][ex1] | 上下文 | 添加 cloud agent 会遵循的自定义说明 |
| [2. Cloud agent][ex2] | 异步智能体 | 将议题分配给 GitHub Copilot cloud agent |
| [3. 自定义智能体][ex3] | 专门智能体 | 审查并使用自定义智能体 |
| [4. 管理智能体][ex4] | 监控 | 监控并引导智能体会话 |
| [5. 迭代][ex5] | 审查 | 审查 PR，根据 Copilot 的工作迭代，并选择后续步骤 |

## 先决条件

参加本研讨会前，请确保具备以下条件：

- [ ] 拥有一个已启用 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划的 GitHub 账户
- [ ] 已为你的账户或组织启用 Copilot cloud agent

> [!TIP]
> 没有付费计划？已验证的学生可以通过 [GitHub Education][callout-student-plan-education] 免费使用 GitHub Copilot。**Copilot Student** 计划包含本研讨会使用的智能体、MCP、代码审查和 Copilot CLI 功能，因此你也可以通过此计划完成所有工作环境。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> 除 Copilot Free 外，**Copilot Student、Pro、Pro+、Business 和 Enterprise** 均提供 cloud agent。使用 Copilot Business 或 Copilot Enterprise 时，管理员必须为你的组织启用该功能。

> [!NOTE]
> 本工作环境未涵盖 MCP。如需了解如何将 MCP 服务器用于 Copilot，请参阅 [CLI 工作环境](../cli/)或 [VS Code 工作环境](../vscode/)。

## 开始

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
