---
title: "第 7课 - 创建并使用 QA智能体"
description: "创建结合议题需求、quality-checks技能和 Playwright MCP的 QA自定义智能体。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks`技能运行自动检查，并使用 Playwright MCP在浏览器中观察筛选体验。现在将在一个具有明确定义 QA流程的自定义智能体中整合这些能力。

在本课中，你将：

- 探索自定义智能体如何使用说明、技能和 MCP工具；
- 创建并检查可复用的质量保证配置；
- 选择 QA智能体，并根据筛选议题审查其发现。

## 场景

在创建拉取请求（PR）之前，Tailspin Toys希望持续审查需求、代码质量、自动检查、测试覆盖率和浏览器行为。自定义智能体可以协调 QA流程并提供可复用报告。

## 什么是自定义智能体？

自定义智能体是在 Markdown配置中定义的 Copilot专门版本。该配置描述智能体的用途、说明和可用工具。对于本研讨会，将在 `.github/agents/qa.agent.md`中定义 QA角色，并在 Copilot CLI中选择它。

你使用的各项自定义能力承担不同工作。存储库说明描述团队标准；`quality-checks`技能封装可重复的检查；Playwright MCP提供浏览器工具；QA配置告诉 Copilot如何使用这些能力评估需求并报告发现。它不会取代这些能力，也不需要另起对话。

## 创建 QA配置

在创建功能 PR之前，先要求 Copilot创建可复用的 QA配置。该配置会同时定义 QA执行的检查及必须遵循的边界。

1. 返回 Codespace，并确认筛选对话处于交互模式。
2. 请默认智能体创建新的自定义智能体：

   ```plaintext
   在 .github/agents/qa.agent.md 中创建名为 QA 的自定义智能体。它应根据议题和已商定的需求检查功能，遵循存储库说明，运行 quality-checks 技能，使用 Playwright MCP验证行为，并在缺少覆盖率时添加测试。

   要求它将每项需求报告为通过、失败或受阻，并提供支持证据。它必须在更改实现代码前询问，并且不得提交更改或创建拉取请求。

   目前只创建配置，以便我审查。
   ```

## 审查配置

使用新智能体前，先审查其配置，确认 Copilot是否捕获了预期的 QA工作流和边界。这样可避免不完整或范围过宽的智能体在你只希望验证功能时修改功能。

1. 输入 `/diff`并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。`description`是必需字段；`name`可选，但提供名称可以让智能体具有清晰的显示名称。
3. 阅读配置说明，并确认 QA从需求出发、遵循存储库说明、运行 `quality-checks`技能并使用 Playwright MCP。
4. 确信 QA会报告支持证据，在更改实现代码前询问，并且不会提交更改或创建拉取请求。
5. 如果生成的配置遗漏了这些职责或边界，请在继续前要求默认智能体修订。

## 根据议题运行 QA

创建配置后，Copilot CLI会在对话开始时加载项目智能体。恢复之前的筛选对话，然后选择 QA，使它能够使用已在上下文中的议题和规划决策。

1. 使用以下提示启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 由于智能体刚刚创建，可能不会出现在可用智能体列表中。但它已经存在，上述命令会激活它。

2. 使用以下提示，请 QA智能体审查功能：

   ```plaintext
   根据议题和计划中的决策审查筛选功能。它是否已准备好创建 PR？
   ```

3. QA智能体开始工作！
4. 完成后阅读它提供的报告！

## 总结和后续步骤

你已向工作流添加可复用的专门角色，并审查了其工作。在本课中，你：

- 探索了自定义智能体如何使用说明、技能和 MCP工具；
- 创建并检查了可复用的质量保证配置；
- 选择了 QA智能体，并根据筛选议题审查了其发现。

现在，实现、技能更新、QA配置、测试和验证报告都已准备好审查。接下来，将它们整合到功能 PR中，并使用[Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
