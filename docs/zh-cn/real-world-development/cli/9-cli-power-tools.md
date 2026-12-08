---
title: "第 9课 - GitHub Copilot CLI中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话和可选云委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

与其他优秀 CLI工具一样，GitHub Copilot CLI提供许多斜杠命令用于交互。这些命令用于公开高级功能、后台信息和附加配置选项。你已经使用过 `/diff`、`/mcp`、`/skills`、`/agent`和 `/pr`等命令。现在探索其他几项实用命令。

在本课中，你将：

- 使用 `/context`和 `/compact`探索 Copilot如何管理对话上下文；
- 使用 `/model`探索可用模型；
- 了解 `/share`如何导出或共享会话；
- 探索用于并行工作、工作树和委派给 cloud agent的可选命令。

## 场景

核心 CLI工作流已完成。接下来查看其他能力，包括管理上下文、切换模型、共享会话，以及可选地委派工作给 [Copilot cloud agent][about-cloud-agent]。

## 探索 Copilot CLI上下文

处理较大或更复杂的任务时，可能会达到模型的最大上下文窗口。Copilot CLI会在需要时自动压缩对话，也可以使用斜杠命令自行检查或压缩。

1. 返回 Codespace；如果 Copilot CLI尚未打开，请从存储库根目录启动。
2. 输入：

   ```plaintext
   /context
   ```

3. 注意模型、当前令牌使用量，以及上下文在系统说明、工具、消息和剩余空间中的划分。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context`并比较结果。如果对话本身较小，变化可能不明显。

> [!NOTE]
> 随着上下文窗口填满，Copilot CLI会自动压缩上下文。如果希望自行控制时机，可使用 `/compact`。切换到不相关任务并希望新建对话时，使用 `/clear`或 `/new`。

## 选择模型

不同模型具有不同优势，开发人员也有不同偏好。Copilot CLI允许列出并选择要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 浏览可用模型及使用信息。
3. 保持当前模型、选择其他模型，或按 <kbd>Esc</kbd>关闭列表。

## 共享会话

团队协作和分享学习内容有助于所有人改进 AI工具的使用方式。`/share`可以将会话导出为 Markdown或 HTML文件、创建可共享链接或发布 GitHub gist。

1. 输入 `/help`并查看已安装版本中的 `/share`选项。
2. 如果希望共享此会话，请选择符合需求的目标，例如使用 `/share file`导出本地 Markdown文件。
3. 向任何人发送或发布前，先审查导出的内容。会话导出可能包含提示、响应和项目详情。

发布链接或 gist是可选操作。请勿发布团队不希望共享的存储库或对话内容。

## 可选：横向扩展或委派

核心研讨会已完成。Copilot CLI还提供适用于更大任务的命令：

- `/fleet`可将独立子任务分配给多个子智能体，并行运行；
- `/worktree`可为独立任务创建隔离的 Git工作树；
- `/delegate`可将任务发送给异步工作的 Copilot cloud agent，智能体可能会创建拉取请求。

这些命令是可选的，因为它们可能创建额外工作树或远程工作。尝试前，请先开启一个全新且范围明确的任务，并通过常规工作流审查结果。如果希望深入了解异步智能体工作，可继续阅读 [cloud agent研讨会][cloud-workshop]。

## 总结和后续步骤

在 Copilot CLI中使用斜杠命令，可以配置工具、共享会话并查看后台情况。在本课中，你：

- 使用 `/context`和 `/compact`探索了 Copilot如何管理对话上下文；
- 使用 `/model`探索了可用模型；
- 了解了 `/share`如何导出或共享会话；
- 探索了用于并行工作、工作树和委派给 cloud agent的可选命令。

Copilot CLI中还有更多斜杠命令值得探索！接下来[回顾所学内容][next-lesson]并了解继续学习的后续步骤，结束本次旅程。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI中的上下文管理][context-management]
- [关于 Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
