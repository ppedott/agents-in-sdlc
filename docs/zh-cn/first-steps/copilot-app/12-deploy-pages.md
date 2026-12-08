---
title: "第 12课 - 使用 GitHub Pages 部署网站"
description: "使用 GitHub Copilot应用配置 Pages 工作流，审查其拉取请求，并验证已上线的 Space Quiz。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

通过 GitHub Pages部署 Space Quiz，为它提供公共访问入口。Copilot可以准备工作流并指导部署，但审查更改并确认网站已上线仍由你负责。

在本课中，你将：

- 要求 Copilot配置 GitHub Pages部署；
- 合并前审查工作流和拉取请求；
- 跟踪部署并验证已发布的网站。

## 场景

Space Quiz已在 GitHub存储库中，但仍需一个简单的方式供他人使用。通过 GitHub Pages发布这个单文件网站后，无需添加服务器或运行时依赖，就能通过公共 URL访问。

## 请 Copilot准备部署

> [!WARNING]
> 创建拉取请求可能会提交并推送代码。在发送此提示前，请审查审批设置和目标存储库。选择 **Approve all**后，不要预期系统会再次显示单独的确认提示。

在 `space-quiz`的 Copilot应用会话中发送以下提示：

```plaintext
为此存储库准备 GitHub Pages 部署。创建一个 GitHub Actions 工作流：如有需要，先构建网站；更改合并到默认分支后，将其部署到 GitHub Pages。创建一个 README，说明应用及其本地运行方法（如果尚不存在）。使用这些更改创建拉取请求，并报告其链接以及所需的 Pages 设置或权限。不要合并，不要启用自动合并，不要更改 Pages 设置，也不要部署。停止并等待我审查。
```

## 审查工作流和拉取请求

1. 确信 README只在存储库尚未包含 README时才会添加。
2. 审查拉取请求中的更改，包括工作流的构建和部署步骤、触发器和权限。
3. 确信工作流从默认分支部署，而不是从尚未合并的拉取请求部署。
4. 请求必要的修正并审查更新后的差异。授权合并前，等待所需的拉取请求检查通过。

## 授权合并和部署

> [!WARNING]
> 以下提示授权智能体合并已审查的拉取请求、更改存储库的 Pages设置并发布网站。仅在完成审查并确认存储库和拉取请求后发送此提示。审批设置可能允许无需再次确认即可执行这些操作。

将 `<PR_NUMBER>`替换为你审查的拉取请求编号，然后发送以下单独提示：

```plaintext
我已审查此存储库中的拉取请求 <PR_NUMBER>，并授权合并和部署。使用 GitHub Actions 启用 GitHub Pages，仅在必需检查通过后合并该拉取请求，并监控部署直至成功。报告已上线网站的最终 URL。如果你没有启用 Pages 或合并的权限，请准确告诉我需要批准或执行哪些操作；在网站上线之前，不要报告成功。
```

![三阶段图：已合并的 space-quiz 拉取请求；成功的 GitHub Actions Deploy website运行，其中包含 Build website、Upload artifact 和 Deploy to Pages步骤；以及位于 yourname.github.io/space-quiz/ 的已上线 Space Quiz。](../../../_images/first-steps-app-pages-deploy.svg)

## 验证部署

1. 跟踪 GitHub Actions部署运行，直至成功。
2. 打开报告的 URL并确认 Space Quiz已加载。

如果智能体无法启用 Pages或合并拉取请求，请按照它提供的具体说明操作。只有部署成功且已上线网站能够加载时，才能视为任务完成。

## 总结和后续步骤

你的 Space Quiz现在已作为实时网站上线；你已亲自验证部署，而不是只依赖智能体的报告。继续阅读[第 13课：审查和后续步骤][next-lesson]。

[next-lesson]: ../13-review/
