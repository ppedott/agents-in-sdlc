---
title: "练习 1 - 自定义说明（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot cloud agent →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，或 Copilot 应了解背景信息，就必须确保相关上下文可用。[说明文件][instruction-files]用于提供这些指导，让 Copilot 不仅了解*要做什么*，还了解*如何做*。

在本练习中，你将：

- 探索项目级上下文、编码准则和文档标准如何通过存储库自定义说明及作用域限定的说明文件传递给 Copilot；
- 在 `.github/copilot-instructions.md` 中添加一条新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 工作环境不同，你不会在这里运行“修改前后”提示对比——Copilot cloud agent 会在 GitHub议题上异步工作，因此难以实时并排展示影响。稍后审查 cloud agent 创建的拉取请求时，你会看到说明文件产生的影响。

## 说明文件

### 场景

作为良好的开发团队，Tailspin Toys 设定了一组开发实践准则和要求，包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并呈现现代风格。
- 应通过 TSDoc 文档注释向代码中添加文档。
- 应在每个文件顶部添加注释块，说明该文件的用途。

通过说明文件，可确保 Copilot 在执行任务时掌握与上述实践相一致的正确信息。

### 自定义说明

自定义说明可以向 Copilot 提供上下文和偏好，帮助它更好地理解你的编码风格与要求。此功能可以引导 Copilot 给出更相关的建议和代码片段。你可以指定首选编码规范、库，甚至希望包含的注释类型。可为整个存储库创建说明，也可为特定任务提供文件级上下文。

说明文件分为两种：

- `.github/copilot-instructions.md`：针对存储库的每个请求都会发送给 Copilot 的单个说明文件。该文件应包含项目级信息，包括技术栈、正在构建的内容概述、最佳实践及其他全局指导。
- `.github/instructions/*.instructions.md`：可为特定任务或文件类型创建。例如，可为语言（如 TypeScript 或 Astro）或任务（如创建 UI组件或一组新的单元测试）提供指南。

> [!NOTE]
> 在集成开发环境中，说明文件仅用于 Copilot Chat 中的代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot cloud agent 在生成代码时都会使用存储库级说明和带 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> 最后，Copilot [支持使用其他标准的说明文件][custom-instructions-support]，包括 `AGENTS.md` 和 `CLAUDE.md`。

### 管理说明文件的最佳实践

创建说明文件的完整讨论超出了本研讨会的范围。不过，示例项目中的内容展示了具有代表性的方式。总体而言：

- 将 `copilot-instructions.md` 中的说明集中于项目级指导，例如正在构建的内容、项目结构和全局编码标准。
- 使用 `*.instructions.md` 文件为文件类型（单元测试、Astro 组件、数据层）或特定任务提供具体说明。
- 使用自然语言，确保指导清晰，并提供代码应该或不应该是什么样子的示例。

说明文件的创建方式并非只有一种，AI 的使用方式也并非只有一种。通过实验，你会找到最适合项目的方法。

> [!TIP]
> 使用 GitHub Copilot 的每个项目都应包含完善的说明文件集合。在探索本项目的说明时，你可能会发现其中包含适用于多种任务的文件，例如 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成说明文件。每个界面公开的方式有所不同（例如，VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`），相关课程会在适用位置说明。
>
> 想寻找模板或起点？可以探索 [awesome-copilot][awesome-copilot]，其中包含说明文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索本项目中的自定义说明文件

花一点时间阅读此存储库附带的说明文件：有一个核心的 `copilot-instructions.md`，以及面向各种任务的 `*.instructions.md` 文件集合。在编辑器或 GitHub Web UI 中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，注意项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等章节。在 **Code standards** 下，注意嵌套的 **GitHub Actions Workflows** 指导。这些指导适用于你与 Copilot 的所有交互。
3. 打开 `.github/instructions` 文件夹并浏览。注意其中包含 Astro 文件、Drizzle 数据层、测试等方面的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段；它设置一个相对于存储库根目录的 glob，用于确定说明适用的文件。这里，任何 TypeScript 测试文件（例如匹配 `**/*.test.ts` 的文件）都会匹配。
5. 留意为创建此项目的单元测试所制定的说明。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到末尾。注意其中指向其他说明文件（如 `unit-tests.instructions.md`）和项目现有文件的链接。这种方式可以将大型说明集拆分为较小、可复用的文件，并将 Copilot 指向生成代码时应遵循的示例。（其中的路径相对于说明文件，而不是存储库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目的编码标准，但尚未要求代码内文档。下一步，你将添加有关 TSDoc 文档注释和文件注释标题的规则。

## 添加新的存储库标准

下一步是在这里进行的一处编辑：添加一条项目级规则，要求在代码中以 TSDoc 文档注释和文件级注释标题提供文档。稍后在此工作环境中分配议题时，cloud agent 会读取此规则并应用。

编辑前，请先创建一个分支（cloud agent 会从议题所针对的分支读取说明，但你仍应以干净的提交保存编辑）：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。接下来确保存储库编码标准已记录，以改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，通常位于第 27 行附近。注意该部分记录了项目的编码标准，但尚未规定代码内文档，因此生成的帮助程序没有文档注释。
3. 在现有标准正下方添加以下 Markdown 行，指示 Copilot 添加文件注释标题和 TSDoc 文档注释：

   ```markdown
   - 每个导出的函数都应包含描述其用途、参数和返回值的 TSDoc 注释。
   - 在导入语句或任何代码之前，为文件添加说明用途的注释块。
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所见，可在存储库级别创建 `.github/copilot-instructions.md` 以提供全局指导，也可通过 `*.instructions.md` 文件为特定语言、文件类型或任务提供说明。对于刚添加的文档注释规则之类的项目级标准，存储库级文件是合适的位置。

## 提交、推送并合并说明更新

cloud agent 从议题所针对的分支读取说明文件。下一练习将议题分配给 Copilot 时，Copilot 会从 `main` 创建分支，因此说明更改必须合并到 `main`，cloud agent 才能读取。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。随后，在下一练习中分配议题时，cloud agent 会读取这些说明。

> [!TIP]
> 如果希望在本研讨会中直接在 `main` 上操作，可以跳过分支步骤并直接提交到 `main`。保留分支步骤是为了让研讨会贴近真实项目中的处理方式。

## 总结和后续步骤

你探索了 Copilot 如何从本项目的说明文件中获取上下文，并向 `.github/copilot-instructions.md` 添加了新的存储库级标准。后续在此工作环境中，cloud agent 创建的拉取请求将应用该标准。

接下来，[将第一个议题分配给 Copilot cloud agent][next-lesson]。

## 资源

- [用于 GitHub Copilot 自定义的说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [为 Copilot 编写更完善的自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot——说明文件和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
