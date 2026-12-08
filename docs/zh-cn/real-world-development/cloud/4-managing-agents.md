---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你要求 Copilot cloud agent 执行三项独立任务，以改善用户体验并添加功能。虽然 cloud agent 可异步自主运行，但监控这些任务仍然很重要。

GitHub.com 上提供了多种管理分配给 cloud agent 的任务的工具，包括[智能体页面][agents-page]。在此任务控制中心中，你可以查看具有开放拉取请求（PR）的所有智能体任务，探索已执行的操作，甚至引导正在进行的会话以提供指导。

在本课程中，你将：

- 探索智能体页面以监控 cloud agent 任务；
- 引导正在进行的会话以请求其他功能。

## 场景

分配智能体创建高对比度模式后，团队认为也应添加浅色模式。由于网站样式更新和切换功能已在实现过程中，因此顺理成章地将此功能一并加入。你希望引导智能体的工作，使其同时添加浅色模式和高对比度模式。

## 审查 Copilot cloud agent 任务

接下来查看分配给 Copilot cloud agent 的所有任务的当前状态。

1. 导航到 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 注意主窗格和左侧窗格中的任务列表。应能看到已分配给 Copilot 的任务，包括：
    - 更新代码库文档；
    - 生成用于修改游戏的 API；
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务。审查 Copilot 已执行的任务，可能包括：
    - 从存储库检出代码；
    - 创建 Copilot 的工作环境；
    - 设置 MCP服务器；
    - 执行完成分配任务所需的各项步骤。

> [!NOTE]
> 具体列出的步骤会根据 Copilot 工作状态和采用的方案有所不同。

4. 注意右侧出现的拉取请求（PR）窗格。此窗格可用于查看 PR 和已更改的文件，以进行进一步监控。

## 引导 cloud agent

既然已经看到活跃任务，接下来请 Copilot 在处理高对比度模式时同时添加浅色模式切换。

1. 选择与添加高对比度模式相关的会话。具体标题会因 Copilot 使用的名称和当前工作状态而有所变化。

    ![任务控制中心中的可访问性会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它显示已完成设置并开始工作。开始看到类似以下的消息时，即表示已进入该状态。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

    ```plaintext
    在实现高对比度模式的同时，也请添加浅色模式。该模式也应提供切换控件，让用户选择所需的显示模式。
    ```

    ![智能体页面上的 cloud agent 任务截图，其中已突出显示 Steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd>发送提示。
5. 注意 Copilot 如何确认提示并将其纳入工作流程。

## 让 Copilot 完成工作

与之前一样，Copilot 会开始处理更新后的任务！发送消息后，它会先完成当前正在进行的步骤，再将新请求纳入工作流程。

和之前一样，这需要几分钟时间；现在正适合暂停并回顾迄今为止学到和探索的内容。

## 总结和后续步骤

本课程介绍了 Copilot 智能体页面，它是监控和引导 GitHub Copilot cloud agent任务的中央中心。通过任务控制中心，你可以跟踪所有活跃和已完成的任务、审查执行中的工作，甚至重定向进行中的任务以调整范围或提供额外指导。

你探索了以下概念：

- 探索任务控制中心和智能体页面以监控 cloud agent 任务；
- 重定向正在进行的会话以请求其他功能。

随着 Copilot 完成可访问性功能的工作，现在可以转向[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
