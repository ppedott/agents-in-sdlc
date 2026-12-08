---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 中的[自定义智能体][custom-agents-concept]允许你创建专门的 AI 助手，以适应开发工作流中的特定任务或领域。通过在存储库的 `.github/agents` 文件夹中使用 Markdown 文件定义智能体，可以向 Copilot 提供聚焦的说明、最佳实践、编码模式和领域知识，使它更有效地处理特定类型的工作。团队可以将专业知识编写为可复用的智能体，例如强制遵循 [WCAG][wcag] 合规性的可访问性智能体、遵循安全编码实践的安全智能体，或维护一致测试模式的测试智能体。

自定义智能体由项目的 `.github/agents` 文件夹中的 Markdown 文件定义，也可全局定义在 `~/.copilot/agents` 中。每个文件都有至少包含 `name` 和 `description` 的 YAML frontmatter，后接用于定义智能体行为、专长和说明的 Markdown提示。

### 自定义智能体与智能体技能的比较

自定义智能体和[智能体技能][agent-skills-concept]在逻辑上有部分重叠。两者主要都通过 Markdown文件定义，并告诉 AI 如何执行操作。区分它们最清晰的方式是：**自定义智能体**是执行者，而**技能**是工具。

自定义智能体拥有自己的上下文窗口，能够在执行工作时编排技能甚至其他智能体。在本实验中，可访问性自定义智能体会根据可访问性指南审查并更新网站；在此过程中，它可能调用拉取请求工作流技能或运行和管理测试的技能。

> [!NOTE]
> 编写自定义智能体没有唯一的“正确”方式。与所有 AI用例一样，应通过测试和迭代找到适合环境和场景的方法。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys 致力于确保众筹平台可供所有用户使用，无论视觉能力或偏好如何。近期用户反馈表明，由于文本与背景颜色的对比度不足，一些用户觉得当前深色主题难以阅读。为解决此可访问性问题，设计团队要求实现用户可切换的高对比度模式。

可访问性至关重要，因此希望尽快实现该功能。接下来将利用自定义智能体生成此功能。

在本练习中，你将：

- 审查现有可访问性自定义智能体；
- 在 Copilot Chat中使用可访问性智能体实现高对比度模式。

## 审查可访问性自定义智能体

系统已为你创建可访问性自定义智能体。接下来审查其内容，以了解它如何引导 Copilot。

返回 Codespace，打开终端，并为可访问性工作从 `main`创建一个新分支（将练习 3 中的筛选 PR 保持独立）：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 注意包含 `name` 和 `description` 字段的 YAML frontmatter。

> [!CAUTION]
> 自定义智能体必须包含带有 `name` 和 `description` 的 frontmatter。

3. 从该文件继续浏览并审查以下章节：
   - 为可访问网站生成代码时的核心职责；
   - 可访问性的最佳实践；
   - HTML、CSS 和 JavaScript 代码示例；
   - 常见陷阱和错误列表。

## 在 Copilot Chat中使用自定义智能体

VS Code 会在 Copilot Chat 视图底部的智能体下拉菜单中显示 `.github/agents` 中定义的每个自定义智能体。可选择自定义智能体，使聊天会话遵循该智能体的说明和工具。

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 Codespace，打开 Copilot Chat面板并选择 **New Chat**，开始干净的新会话。模式和模型选择因练习而异，相关步骤会在必要位置说明。

1. 如果尚未选择，请在 Chat视图的智能体下拉菜单中选择 **Agent**。

   ![显示 Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 选择聊天视图底部的智能体下拉菜单（其中显示当前智能体；默认情况下是 **default**）。
3. 从可用智能体列表中选择 **Accessibility agent**。
4. 向可访问性智能体发送以下提示：

    ```plaintext
    为网站添加高对比度模式。应提供用户可设置的高对比度切换控件，并使用浏览器的本地存储，使设置在页面重新加载后仍然保留。
    ```

5. Copilot Chat会开始工作：它会探索代码库、提出更改并将编辑应用到项目文件。每项编辑都会连同文件路径和可审查的差异以内联方式显示在聊天中。
6. 编辑落地时，**Files changed**指示器会更新，以便查看智能体修改的工作集。

> [!NOTE]
> 此过程可能需要几分钟。Copilot会对存储库进行实际更改；工作时会编辑 Astro组件、CSS以及相关测试等现有文件。

将在下一练习中审查并引导正在进行的工作。

## 总结和后续步骤

本课程介绍了 GitHub Copilot 中的[自定义智能体][custom-agents]，即针对特定任务和领域定制的专门 AI 助手。通过自定义智能体，可以将团队的专业知识和标准编写为可复用智能体，引导 Copilot 更有效地处理特定类型的工作。

你探索了以下概念：

- 如何定义自定义智能体；
- 如何在 Copilot Chat智能体模式中使用自定义智能体。

接下来，你将[监控并引导智能体的工作][next-lesson]，实时审查更改，并为同一会话添加浅色模式切换。

## 资源

- [关于自定义智能体][custom-agents]
- [在集成开发环境中创建自定义智能体][creating-custom-agents-ide]
- [VS Code中的自定义智能体][custom-agents-vscode]
- [自定义智能体配置][custom-agents-config]
- [awesome-copilot 上的自定义智能体][awesome-copilot-agents]

---

| [← 上一课：使用 Playwright MCP服务器测试功能][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
