---
title: "第 10课 - 总结与后续步骤"
description: "回顾 Copilot CLI工作流、两个拉取请求、可复用的自定义项和其他资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你在连续的 Tailspin Toys工作流中使用了 GitHub Copilot CLI。你：

- 准备了 Codespace，安装 Copilot CLI，探索了项目，并找到了种子筛选议题；
- 添加了星级评分，在转发的浏览器中审查结果，并手动合并了第一个拉取请求（PR）；
- 从筛选议题出发，在计划模式中确定方案，在自动驾驶模式中构建，并在交互模式中审查；
- 使用自定义说明引导智能体，然后自定义现有的 `quality-checks`技能并用它运行单元测试、lint和类型检查；
- 添加了 Playwright模型上下文协议（MCP）服务器，并用它在真实浏览器中探索筛选功能；
- 创建并选择质量保证（QA）自定义智能体，以评估需求、覆盖率、技能结果和浏览器证据；
- 审查完整的筛选更改，并为筛选 PR授权 Agent Merge；
- 探索了用于上下文、模型、共享和可选云委派的斜杠命令。

## 已交付的内容

研讨会包含两个 PR里程碑，每个里程碑都位于由更新后的 `main`创建的独立分支上：

1. **星级评分**：在游戏卡片上显示现有的 `starRating`及明确的未评分状态；
2. **筛选和质量工作流**：实现筛选、更新说明并应用于功能、自定义 `quality-checks`报告、创建 QA配置，并包含相关测试。

从规划筛选到创建 PR，你始终使用同一对话和分支。为简化研讨会，本课程将这些工作合并到一个 PR中。

## 不同类型的验证

你通过多种方式检查代码：自动测试、亲自在浏览器中检查，以及 Copilot通过 MCP在浏览器中的探索。`quality-checks`技能运行了单元测试、lint和类型检查，并以新格式报告结果。在创建 PR前，QA将这些结果与需求和测试覆盖率审查结合起来。

添加的测试应填补真正的缺口；无需新增测试的 QA运行也可能是正确的。授权合并前，应审查代码和证据，并在更改后刷新受影响的证据。

## 最佳实践

提供给 Copilot的上下文和工具会影响它的工作。在本研讨会中，你更新了说明、自定义了技能、创建了 QA配置，并配置了 MCP服务器。可跨对话复用这些自定义项，并根据团队需求变化进行调整。说明用于设定标准，技能描述可重复任务，自定义智能体定义专门角色，MCP服务器连接外部工具。应审查实际更改和工具结果，而不仅是智能体的摘要。

根据任务匹配**模式和模型**。使用 **Plan**在构建前思考方案，使用 **Interactive**在聚焦更改中保持参与，使用 **Autopilot**处理范围明确的任务。例行编辑可选择更快的模型，复杂工作可选择能力更强的模型。

上下文的重要性不亚于基础设施。清楚说明希望构建*什么*、*为什么*以及*如何*构建，会显著改变输出。

## 更多探索

你已覆盖核心工作流。以下是值得了解的其他 CLI功能：

- `/review`：请求代码审查智能体分析更改；
- `/rubber-duck`：讨论问题并获得另一种视角；
- `/fleet`：并行编排独立子任务；
- `/worktree`：隔离独立任务；
- `/delegate`：将任务发送给 Copilot cloud agent。

## 后续步骤

提高任何工具使用水平的最佳方法是持续使用！可将它用于生产代码、业余项目，或你构思多年却一直没有动手的应用。与团队分享所学，也向他们学习。并且，一如既往地探索文档。

如果希望从终端扩展 Tailspin Toys，请继续阅读可选的 [Foundry Backer Concierge 系列][foundry]。若要比较其他环境，可探索 [VS Code研讨会][vscode]、[GitHub Copilot应用研讨会][app]或 [Copilot cloud agent研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
