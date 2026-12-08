---
title: "第 4课 - 使用自定义说明引导 Copilot"
description: "探索存储库说明，添加文档标准，并将它应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI时，上下文至关重要。如果任务需要按特定方式完成，应让 Copilot可以获取相应指导。[说明文件][instruction-files]不仅描述需要什么代码，还描述代码应如何组织。现在筛选功能已构建完成，接下来探索 Copilot使用的说明、添加文档标准，并将它应用于代码。

在本课中，你将：

- 探索存储库说明和作用域限定的说明文件如何传递给智能体；
- 更新说明文件，确保遵循编码标准；
- 查看说明文件对代码的影响。

## 场景

作为优秀的开发团队，Tailspin Toys制定了开发实践准则和要求，包括：

- 注释应解释意图和非显而易见的决策，而不是复述代码；
- `db/`和 `src/lib/`中的导出函数应使用 TSDoc/JSDoc记录用途、参数和返回值，并在存在时包含可注入的 `db`参数；
- 可复用的 Astro组件应记录 `Props`契约，相关代码更改后注释应保持更新；
- 应保留现有的格式化和 lint指导。

通过说明文件，可确保 Copilot获得与上述实践一致的正确信息。

## 说明文件

自定义说明允许向 Copilot提供上下文和偏好，帮助它更好地理解编码风格与要求。这项强大功能可以引导 Copilot给出更相关的建议和代码片段。可指定首选编码规范、库，甚至希望包含的注释类型。可为整个存储库创建说明，也可为特定文件类型提供任务级上下文。

说明文件分为两种：

- `.github/copilot-instructions.md`：针对存储库的每个请求都会发送给 Copilot的单个说明文件，应包含与大多数请求相关的项目级信息；
- `.github/instructions/*.instructions.md`文件：为特定语言、文件类型或任务提供指导。

> [!NOTE]
> 不同环境支持的说明格式和功能可能有所差异。在依赖特定格式前，请查阅[自定义说明支持参考][custom-instructions-support]。

## 探索本项目中的自定义说明文件

为了帮助开始工作，启动项目中已包含一组说明文件。现在先探索现有内容，再进行更改并观察影响。

1. 返回 Codespace。
2. 在 Codespaces编辑器（不在终端中）中打开 `.github/copilot-instructions.md`。
3. 浏览该文件，留意项目简介及编码指导。这些说明适用于此存储库中与 Copilot的所有交互。
4. 打开 `.github/instructions`文件夹并浏览其中的文件。注意其中包含 Astro文件、Drizzle数据层、测试等方面的说明。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo`字段；它设置决定说明适用于哪些文件的 glob。
6. 打开 `.github/instructions/drizzle.instructions.md`并留意其中指向其他说明文件和现有项目文件的链接。这允许将大型说明集拆分为较小、可复用的文件，并将 Copilot指向应遵循的示例。

## 更新说明文件以符合团队指导

现有文件是良好起点，但仍有不足。接下来修改核心的 `copilot-instructions.md`文件，确保新生成的 TypeScript包含 TSDoc注释。

1. 在 `.github/copilot-instructions.md`中找到标题为 **Code formatting guidance**的章节，通常位于第 35 行附近。
2. 将以下内容添加为最后一个项目：

   ```markdown
   - 所有新的 TypeScript 都应包含 TSDoc 注释以提供文档说明。
   ```

文件会自动保存！

## 使用更新后的指导

Copilot CLI会在对话开始时加载存储库说明。保存更新后的说明后，退出并恢复筛选对话，让 Copilot以新指导开始，同时保留功能上下文。

1. 如果筛选对话仍然打开，请输入 `/exit`关闭它。Copilot CLI会自动保存对话。
2. 在 `game-filters-cli`分支的存储库根目录中恢复保存的对话：

   ```bash
   copilot --resume
   ```

   如有提示，选择筛选对话，并确认已检出 `game-filters-cli`分支。
3. 要求 Copilot应用更新后的指导：

   ```plaintext
   我们刚刚更新了说明和代码指导。能否更新你生成的代码，使其符合这些指导？
   ```

4. 输入 `/diff`并逐一阅读已更改的 TypeScript文件。注意新生成的 TSDoc注释，并确认它们准确解释了代码。

## 总结和后续步骤

你探索了 Copilot CLI如何从说明文件获取上下文，并将新标准应用于功能。具体来说，你：

- 探索了存储库说明和作用域限定的说明文件如何传递给智能体；
- 更新了说明文件，确保遵循编码标准；
- 看到了说明文件对代码的影响。

接下来，[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保持续运行 lint和测试。

## 资源

- [为 Copilot CLI添加自定义说明][instruction-files]
- [自定义说明支持][custom-instructions-support]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [Awesome Copilot——说明文件和其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
