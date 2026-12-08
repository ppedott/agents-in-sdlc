---
title: "练习 1 - 自定义说明（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，或 Copilot 应了解背景信息，就应确保可访问到相关上下文。与 Copilot 共享特定上下文的方法有多种，其中最重要的是[说明文件][instruction-files]，用于提供代码生成指导。

在本练习中，你将：

- 探索项目级上下文、编码准则和文档标准如何通过存储库自定义说明及作用域限定的说明文件传递给 Copilot；
- 在*当前*说明可用的情况下，生成第一个筛选数据切片（发布者帮助程序）；
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准；
- 重新发送相同提示，观察生成的代码是否采用新标准；
- 将说明更新和筛选切片提交到 `main`，以便 Copilot 在下一练习中使用更新后的指导。

> [!CAUTION]
> 生成的代码可能不完全符合你设定的某些标准。Copilot具有非确定性。本练习的重点是观察更新说明后行为变化的趋势，而不是逐字符匹配输出。

## 说明文件

### 场景

作为良好的开发团队，Tailspin Toys 设定了一组开发实践准则和要求，包括：

- 数据层始终需要单元测试；
- UI 应采用深色模式并呈现现代风格；
- 应通过 TSDoc 文档注释向代码中添加文档；
- 应在每个文件顶部添加注释块，说明该文件的用途。

通过说明文件，可确保 Copilot 获得与上述实践一致的正确信息。

### 自定义说明

自定义说明可以向 Copilot 提供上下文和偏好，帮助它更好地理解编码风格与要求。此功能可以引导 Copilot 给出更相关的建议和代码片段。你可以指定首选编码规范、库，甚至希望包含的注释类型。可为整个存储库创建说明，也可为特定文件类型提供任务级上下文。

说明文件分为两种：

- `.github/copilot-instructions.md`：针对存储库的每个请求都会发送给 Copilot 的单个说明文件。该文件应包含项目级信息，包括技术栈、正在构建的内容概述、最佳实践及其他全局指导；
- `.github/instructions/*.instructions.md`：可为特定任务或文件类型创建，例如 TypeScript 或 Astro 等语言，或创建 UI组件、新增单元测试等任务。

> [!NOTE]
> 在集成开发环境中，说明文件仅用于 Copilot Chat 中的代码生成，不用于代码补全或下一步编辑建议。
>
> 生成代码时，Copilot Chat、Copilot CLI 和 Copilot cloud agent 都会使用存储库级说明和带 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> 最后，Copilot [支持使用其他标准的说明文件][custom-instructions-support]，包括 `AGENTS.md` 和 `CLAUDE.md`。

### 管理说明文件的最佳实践

关于创建说明文件的完整讨论超出本研讨会范围。不过，示例项目中的实例展示了具有代表性的方法。总体而言：

- 将 `copilot-instructions.md` 中的说明集中于项目级指导，例如正在构建的内容、项目结构和全局编码标准；
- 使用 `*.instructions.md` 文件为文件类型（单元测试、Astro组件、数据层）或特定任务提供具体说明；
- 使用自然语言，确保指导清晰，并提供代码应该或不应该是什么样子的示例。

说明文件没有唯一的创建方式，AI的使用方式也没有唯一标准。通过实验，你会找到最适合项目的方法。

> [!TIP]
> 使用 GitHub Copilot 的每个项目都应包含完善的说明文件集合。探索本项目中的说明时，你可能会发现适用于多种任务的文件，包括 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成说明文件。每个界面公开的方式有所不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`；相关课程会在适用位置说明。
>
> 想寻找模板或起点？可探索 [awesome-copilot][awesome-copilot]，其中包含说明文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索本项目中的自定义说明文件

花一点时间阅读此存储库附带的说明文件：有一个核心的 `copilot-instructions.md`，以及面向各种任务的 `*.instructions.md` 文件集合。可在编辑器或 GitHub Web UI 中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，注意项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等章节。在 **Code standards** 下，注意嵌套的 **GitHub Actions Workflows**指导；这些适用于与 Copilot 的所有交互。
3. 打开 `.github/instructions` 文件夹并浏览。注意其中包含 Astro 文件、Drizzle 数据层、测试等方面的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段；它设置相对于存储库根目录的 glob，用于确定说明适用的文件。此处任何 TypeScript 测试文件（例如匹配 `**/*.test.ts` 的文件）都会匹配。
5. 留意为创建此项目单元测试而制定的说明。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到末尾。注意其中指向其他说明文件（如 `unit-tests.instructions.md`）和项目现有文件的链接。此方法可以将大型说明集拆分为较小、可复用的文件，并将 Copilot 指向生成代码时应遵循的示例。（其中的路径相对于说明文件，而不是存储库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目的编码标准，但尚未要求代码内文档。下一步，你将添加有关 TSDoc 文档注释和文件注释标题的规则。

## 为更改创建分支

现在先按照最佳实践，为更改创建一个分支。

1. 从上一练习返回 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新说明前使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始干净的新会话。模式和模型选择因练习而异，相关步骤会在必要位置说明。

要查看自定义说明的影响，请先在当前说明文件已加载的情况下发送提示。稍后更新说明，并重新发送相同提示以观察差异。

1. 关闭上一练习中的所有编辑器标签页，使 Copilot 只获取所需上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道帮助程序应存放的位置。
3. 在 Chat视图的智能体下拉菜单中选择 **Agent**，以便 Copilot 应用文件更改。

   ![显示 Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   创建或更新 src/lib/publishers.ts，添加一个数据访问帮助程序，返回包含每个发布者名称和 ID 的发布者列表，并应用文件更改。
   ```

5. Copilot 会探索项目并应用代码更新，通常涉及帮助程序文件及其测试。
6. 注意，拟议的帮助程序是一个带类型的函数；它以 `db` 客户端作为第一个参数，并返回带类型的发布者数组。这来自 `.github/instructions/drizzle.instructions.md` 中的数据层约定（该文件适用于 `src/lib/*.ts`）。
7. 注意拟议代码**缺少** TSDoc 文档注释和文件级注释标题。

> [!CAUTION]
> 由于 Copilot具有概率性，即使未明确要求，它也可能添加文档注释。如果发生这种情况也没关系；更新说明后的*一致性*改善仍然是本练习的重点。

## 添加新的存储库标准

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。接下来确保存储库编码标准已记录，以改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到通常位于第 27 行附近的 **Code formatting requirements**部分。注意该部分记录了项目编码标准，但尚未规定代码内文档，这正是生成的帮助程序没有文档注释的原因。
3. 在现有标准正下方添加以下 Markdown 行，指示 Copilot 添加文件注释标题和 TSDoc 文档注释：

   ```markdown
   - 每个导出的函数都应包含描述其用途、参数和返回值的 TSDoc 注释。
   - 在导入语句或任何代码之前，为文件添加说明用途的注释块。
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所见，可在存储库级别创建 `.github/copilot-instructions.md`，以提供全局指导，也可通过 `*.instructions.md` 文件为特定语言、文件类型或任务提供说明。刚添加的文档注释规则属于项目级标准，存储库级文件是合适的位置。

## 重新运行提示并观察变化

1. 返回 Copilot Chat并选择 **New Chat** 清空缓冲区。
2. 回到 `src/lib/publishers.ts`，让 Copilot 聚焦于正确文件。
3. 发送与之前相同的提示：

   ```plaintext
   创建或更新 src/lib/publishers.ts，添加一个数据访问帮助程序，返回包含每个发布者名称和 ID 的发布者列表，并应用文件更改。
   ```

4. 注意拟议文件现在以类似以下的注释块开头：

   ```typescript
   /**
    * Tailspin Toys Crowd Funding 平台的发布者数据访问帮助程序。
    * 提供从数据库检索发布者信息的函数。
    */
   ```

5. 注意拟议函数现在包含类似以下的 TSDoc 注释：

   ```typescript
   /**
    * 返回包含发布者 ID 和名称的发布者列表。
    *
    * @param db - Drizzle 数据库客户端。
    * @returns 解析为发布者对象数组的 Promise。
    */
   ```

你已引导 Copilot 遵循新的项目标准，并将其应用于下一练习将继续使用的真实代码。

## 提交说明并推送分支

说明文件与存储库中的任何资源一样，使用与其他项目相同的源代码控制方法管理。现在提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
2. 在终端中运行以下命令，确认说明更新和帮助程序更改已存在：

   ```bash
   git status
   ```

3. 暂存并提交说明更新以及 Copilot 为帮助程序基础所更改的所有文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示了其他支持性更新（例如测试），也将这些文件添加到暂存区。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 将分支推送到存储库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

推送分支后，应创建拉取请求并将它关联到待办事项中的文档标准议题。虽然可以手动操作，但由于项目已连接 GitHub工具，也可以让 Copilot 代劳。

> [!NOTE]
> 这是 Copilot 首次代表你在 GitHub上执行操作。项目模板已经将 GitHub工具连接到工作区，无需额外设置；Copilot 首次使用工具时，VS Code可能提示登录 GitHub。按照提示授权即可。下一练习将了解此连接（模型上下文协议）的工作方式。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat视图，并确保智能体选择器中已选择 **Agent**。
3. 要求 Copilot 查找与更新说明文件相关的议题，并从当前分支创建 PR，说明本次说明更新和即将用于筛选工作的发布者帮助程序基础：

   ```text
   查找与更新说明文件相关的议题。从当前分支创建新的 PR，说明该 PR 会关闭该议题，并注明我们还为即将进行的筛选工作添加了发布者帮助程序基础。
   ```

4. Copilot 会开始查找议题并创建 PR。
5. 如提示 **Allow** Copilot 代表你执行 GitHub操作，请审查命令并酌情选择 **Allow**。
6. PR 创建后，要求 Copilot 合并 PR，并使用以下提示将本地分支切回 `main`：

   ```text
   将 PR 合并到 main。然后在本地切换回 main，并拉取最新代码，以确保保持最新状态。
   ```

7. 如提示 **Allow** Copilot 代表你执行 GitHub操作和运行 shell命令，请审查命令并酌情选择 **Allow**。

借助 GitHub Copilot，你已创建并合并拉取请求！

## 总结和后续步骤

你探索了 Copilot 如何从本项目的说明文件中获取上下文，然后在 VS Code中使用 Copilot Chat：

- 发送代码生成提示，并观察 Copilot 使用*现有*说明时生成的内容；
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准；
- 重新发送相同提示，并观察拟议代码采用新标准；
- 将说明更新和帮助程序基础提交到 `main`，供下一练习构建。

接下来，你将在[智能体模式][next-lesson]中应用这些说明，让 Copilot 在整个代码库中添加新功能。

## 资源

- [用于 GitHub Copilot 自定义的说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [为 Copilot 编写更优自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 的个人自定义说明][personal-instructions]
- [Awesome Copilot——说明文件和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
