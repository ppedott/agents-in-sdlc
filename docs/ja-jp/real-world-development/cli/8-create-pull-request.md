---
title: "レッスン 8 - 機能 PR を作成して mergeする"
description: "フィルター、instruction、skill 更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルター実装、instruction 更新、skill 更新、品質保証（QA）プロファイル、テストは 1つのブランチに保存されています。まとめて確認し、pull request を作成します。星評価の pull request (PR) は自分で mergeしましたが、今回は**Agent Merge**にプロセスを任せます。

> [!NOTE]
> 通常、機能、instruction 更新、skill 更新、QA エージェントは別々の PR に分割します。ワークショップを簡略化するため、フィルターと品質ワークフロー全体を 1つの会話とブランチにまとめ、この PRに含めました。

このレッスンでは、次の作業を行います。

- Agent Merge と mergeライフサイクルの自動化方法を学ぶ。
- 機能変更全体と検証証拠を確認する。
- フィルター PR を作成する。
- レビュー後にのみ Agent Merge を有効にし、PR が mergeされたことを確認する。

## シナリオ

フィルター ワークフロー全体で、Copilot を使って機能の計画、実装、検証を行いました。Tailspin Toys は、開発者が merge権限を管理し続けながら、残りの PR 作業を自動化したいと考えています。

## Agent Merge の概要

**Agent Merge** は、pull request を完了するために必要な残りの作業を自動化します。有効にすると、Copilot は PR を阻害している要因を処理します。失敗した継続的インテグレーション（CI）チェックの修正、レビュー コメントへの対応、必要に応じた rebaseを行い、リポジトリで許可されている場合は GitHub の自動 mergeを有効にします。

これまで、**Merge pull request** は自分で選択していました。Agent Merge にその責任を任せられます。作業を確認し、準備ができていると判断してから Agent Merge を有効にしてください。

## Agent Merge を使って PR を管理する

コードを作成できたので、まとめて確認し、PR を作成し、残りのプロセスを Agent Merge に任せましょう。

1. Codespace に戻ります。
2. `/agent` を入力してエージェント ダイアログを開きます。
3. オプションの一覧から **Default** を選択し、<kbd>Enter</kbd>キーを押します。
4. `/pr create` コマンドを使って新しい PR を作成します。
5. `/pr agentmerge` を使って agent mergeを有効にします。
6. Copilot は PR の継続的インテグレーション処理を監視します。すべて成功すると mergeを実行します。
7. Copilotから「PR #14 was squash-merged successfully」のようなメッセージが表示されることを確認します。

> [!IMPORTANT]
> Agent Merge は、必須承認、ブランチ保護、mergeキュー、リポジトリ設定、不足している権限を迂回しません。ブロックされた場合は報告された理由を確認し、リポジトリで許可されている場合は、レビュー済みの mergeを手動で完了してください。

## まとめと次のステップ

コード生成、テスト、コード検証、pull request プロセスなど、開発プロセスの複数の部分を自動化しました。具体的には、次の作業を行いました。

- Agent Merge と mergeライフサイクルの自動化方法を学習した。
- 機能変更全体と検証証拠を確認した。
- フィルター PR を作成した。
- レビュー後にのみ Agent Merge を有効にし、PR が mergeされたことを確認した。

次は、コンテキスト、モデル、共有、cloud delegationに便利な[Copilot CLI のスラッシュ コマンドをさらに確認][next-lesson]します。

## リソース

- [Copilot CLIで pull request を管理する][manage-prs]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
