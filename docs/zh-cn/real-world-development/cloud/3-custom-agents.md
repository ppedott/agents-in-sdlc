---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 中的[自定义智能体][custom-agents-concept]允许你创建专门的 AI 助手，以适应开发工作流中的特定任务或领域。通过在存储库的 `.github/agents` 文件夹中使用 Markdown 文件定义智能体，可以向 Copilot 提供聚焦的说明、最佳实践、编码模式和领域知识，引导它更有效地处理特定类型的工作。团队可以将专业知识编写为可复用的智能体，例如强制遵循 [WCAG][wcag] 合规性的可访问性智能体、遵循安全编码实践的安全智能体，或维护一致测试模式的测试智能体。

自定义智能体由项目的 `.github/agents` 文件夹中的 Markdown 文件定义，也可全局定义在 `~/.copilot/agents` 中。每个文件都有至少包含 `name` 和 `description` 的 YAML frontmatter，后接用于定义智能体行为、专长和说明的 Markdown 提示。

### 自定义智能体与智能体技能的比较

自定义智能体和[智能体技能][agent-skills-concept]在逻辑上有部分重叠。两者主要都通过 Markdown 文件定义，并告诉 AI 如何执行操作。区分它们最清晰的方式是：**自定义智能体**是执行者，而**技能**是工具。

自定义智能体拥有自己的上下文窗口，能够在执行工作时编排技能甚至其他智能体。在本实验中，可访问性自定义智能体会根据可访问性指南审查并更新网站；在此过程中，它可以调用拉取请求工作流技能或运行和管理测试的技能。

> [!NOTE]
> 编写自定义智能体没有唯一的“正确”方式。与所有 AI用例一样，应通过测试和迭代找到适合环境和场景的方法。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

你将通过自定义智能体探索以下内容：

- 如何定义自定义智能体；
- 如何将任务分配给自定义智能体。

## 场景

Tailspin Toys 致力于确保其众筹平台可供所有用户使用，无论他们的视觉能力或偏好如何。近期用户反馈表明，由于文本与背景颜色的对比度不足，一些用户觉得当前深色主题难以阅读。为解决此可访问性问题，设计团队要求实现可切换的高对比度模式。

可访问性至关重要，因此你希望尽快实现该功能。接下来将利用自定义智能体生成此功能。

## 审查可访问性自定义智能体

系统已为你创建可访问性自定义智能体。接下来审查其内容，以了解它如何引导 Copilot。

返回 Codespace，然后审查可访问性自定义智能体文件：

1. 打开 `.github/agents/accessibility.md`。
2. 注意其中包含 `name` 和 `description` 字段的 YAML frontmatter。

> [!CAUTION]
> 自定义智能体必须包含带有 `name` 和 `description` 的 frontmatter。

3. 从该文件继续浏览并审查以下章节：
   - 为可访问网站生成代码时的核心职责；
   - 可访问性的最佳实践；
   - HTML、CSS 和 JavaScript 代码示例；
   - 常见陷阱和错误列表。

## 创建并分配议题

任务控制中心是管理环境中所有智能体工作的中心位置。你可以将任务分配给 Copilot cloud agent、监控任务，甚至重定向任务并提供额外指导。现在开始分配任务，让 Copilot 创建高对比度模式。

1. 导航到你的存储库。
2. 选择议题选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 创建新议题。
5. 将 **Title** 设置为 `Add high contrast mode to website`。
6. 将 **Description** 设置为：

    ```plaintext
    我们需要为网站添加高对比度模式。应提供用户可设置的高对比度切换控件，并将设置存储在浏览器的本地存储中。
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。
9. 从自定义智能体列表中选择 **Accessibility agent**。

    ![带有自定义智能体和可访问性高亮的 cloud agent 分配截图](../../../_images/ex5-select-custom-agent.png)

10. 选择 **Assign**。
11. Copilot 会在后台开始处理任务！

## 总结和后续步骤

本课程介绍了 GitHub Copilot 中的[自定义智能体][custom-agents]，即针对特定任务和领域定制的专门 AI 助手。通过自定义智能体，可以将团队的专业知识和标准编写为可复用智能体，引导 Copilot 更有效地处理特定类型的工作。

你探索了以下概念：

- 如何定义自定义智能体；
- 如何将任务分配给自定义智能体。

随着 Copilot 开始实现高对比度模式，现在可以转向在任务控制中心中[监控并引导智能体会话][next-lesson]。

## 资源

- [关于自定义智能体][custom-agents]
- [为组织准备使用自定义智能体][org-custom-agents]
- [为企业准备使用自定义智能体][enterprise-custom-agents]

---

| [← 上一课：GitHub Copilot cloud agent][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
