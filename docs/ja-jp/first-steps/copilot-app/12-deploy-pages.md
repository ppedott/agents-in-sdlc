---
title: "レッスン 12 - GitHub Pages でサイトをデプロイする"
description: "GitHub Copilot app を使って Pages ワークフローを設定し、pull request をレビューして、公開された Space Quiz を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使って Space Quiz をデプロイし、一般公開できる場所を提供します。Copilot はワークフローの準備とデプロイ手順を案内できますが、変更をレビューし、サイトが公開されていることを確認する責任は開発者にあります。

このレッスンでは、次の作業を行います。

- Copilot に GitHub Pages デプロイの設定を依頼する。
- merge前にワークフローと pull request をレビューする。
- デプロイを確認し、公開されたサイトを検証する。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、人が簡単に試せる方法が必要です。単一ファイルのサイトを GitHub Pages で公開すると、サーバーやランタイム依存関係を追加せずに、公開 URLから利用できるようになります。

## Copilot にデプロイの準備を依頼する

> [!WARNING]
> pull request を作成すると、コードを commitして pushする場合があります。プロンプトを送信する前に、承認設定と対象リポジトリを確認してください。**Approve all** を使用する場合は、個別の確認プロンプトは表示されないものとして扱ってください。

`space-quiz` の Copilot app セッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローと pull request をレビューする

1. リポジトリに README がない場合にのみ README が追加されることを確認します。
2. ワークフローのビルドとデプロイの手順、トリガー、権限を含む pull request の変更をレビューします。
3. ワークフローが、mergeされていない pull requestではなく、既定のブランチからデプロイすることを確認します。
4. 修正を依頼し、更新された diff をレビューします。mergeを承認する前に、必要な pull request チェックがすべて passするまで待ちます。

## mergeとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、エージェントにレビュー済みの pull request の merge、リポジトリの Pages 設定の変更、サイトの公開を承認するものです。レビューを完了し、リポジトリと pull request を確認した後にのみ送信してください。承認設定によっては、追加の確認プロンプトなしでこれらの操作が実行される場合があります。

レビューした pull request の番号に `<PR_NUMBER>` を置き換え、別のプロンプトとして送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![3段階の図: mergeされた space-quiz pull request、Build website、Upload artifact、Deploy to Pages の各ステップを示す成功した GitHub Actions の Deploy website 実行、yourname.github.io/space-quiz/ に公開された Space Quiz](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを検証する

1. GitHub Actions のデプロイ実行を確認し、成功するまで追跡します。
2. 報告された URL を開き、Space Quizが読み込まれることを確認します。

エージェントが Pages を有効化または pull request を mergeできない場合は、エージェントが示した具体的な手順に従ってください。デプロイが成功し、公開されたサイトが読み込まれるまで、タスクは完了とみなさないでください。

## まとめと次のステップ

Space Quiz が公開サイトとして利用できるようになり、エージェントの報告だけでなくデプロイを確認しました。[レッスン 13: まとめと次のステップ][next-lesson]へ進んでください。

[next-lesson]: ../13-review/
