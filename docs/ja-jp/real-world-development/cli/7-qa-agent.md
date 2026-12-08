---
title: "レッスン 7 - QA エージェントを作成して使用する"
description: "issue の要件、quality-checks skill、Playwright MCP を組み合わせる QA カスタムエージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill を使って自動チェックを実行し、Playwright MCP を使ってブラウザー上のフィルター操作を確認しました。ここでは、明確に定義された QA プロセスを持つカスタムエージェントに、これらの機能を統合します。

このレッスンでは、次の作業を行います。

- カスタムエージェントが instruction、skill、MCP tool と連携する仕組みを確認する。
- 再利用可能な品質保証プロファイルを作成して確認する。
- QA エージェントを選択し、フィルター issue に照らして findings を確認する。

## シナリオ

Tailspin Toys は、pull request (PR) を作成する前に要件、コード品質、自動チェック、テスト カバレッジ、ブラウザー動作を一貫してレビューしたいと考えています。カスタムエージェントは QA プロセスを統合し、再利用可能なレポートを提供できます。

## カスタムエージェントとは

カスタムエージェントは、Markdown プロファイルで定義された Copilot の専門バージョンです。プロファイルには、エージェントの目的、instruction、利用可能なツールを記述します。このワークショップでは、`.github/agents/qa.agent.md`に QA 役割を定義し、Copilot CLIで選択します。

使用しているカスタマイズには、それぞれ異なる役割があります。リポジトリ instructions はチームの標準を示します。`quality-checks` skill は反復可能なチェックをまとめます。Playwright MCP はブラウザー tool を提供します。QA プロファイルは、要件を評価して findings を報告するためにこれらの機能をどのように使用するかを Copilot に指示します。これらを置き換えたり、別の会話を必要としたりしません。

## QA プロファイルを作成する

機能の PR を作成する前に、再利用可能な QA プロファイルを作成します。プロファイルは QA が実行するチェックと、守るべき境界を定義します。

1. Codespace に戻り、フィルター会話が Interactive モードになっていることを確認します。
2. デフォルト エージェントに新しいカスタムエージェントの作成を依頼します。

   ```plaintext
   `.github/agents/qa.agent.md` に QA という名前のカスタムエージェントを作成してください。issue と合意済みの要件に照らして機能を確認し、リポジトリ instructions に従い、quality-checks skill を実行し、Playwright MCP を使って動作を検証し、カバレッジ不足を補うテストを追加します。

   各要件について、裏付けとなる証拠とともに pass、fail、blocked を報告してください。実装コードを変更する前に確認を求め、commitや pull requestは作成しないでください。

   今はレビューできるようにプロファイルだけを作成してください。
   ```

## プロファイルを確認する

新しいエージェントを使用する前にプロファイルを確認し、意図した QA ワークフローと境界が Copilot に反映されていることを確認します。これにより、不完全または範囲が広すぎるエージェントが機能を変更するのを防ぎます。

1. `/diff` を入力し、`.github/agents/qa.agent.md`を開きます。
2. frontmatter を確認します。`description` は必須です。`name` は省略可能ですが、指定するとエージェントに明確な表示名が付与されます。
3. プロファイル instruction を確認し、QA が要件から開始し、リポジトリ instructions に従い、`quality-checks` skill を実行し、Playwright MCP を使用することを確認します。
4. QA が裏付けとなる証拠を報告し、実装コードを変更する前に確認を求め、commitや pull requestを作成しないことを確認します。
5. 生成されたプロファイルに責務または境界が不足している場合は、続行前にデフォルト エージェントに修正を依頼します。

## issueに対して QA を実行する

Copilot CLI は会話開始時にプロジェクト エージェントを読み込みます。プロファイル作成後に同じフィルター会話を再開し、issue と計画判断がコンテキストに含まれるよう QA を選択します。

1. 次のプロンプトを使ってエージェントを有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> エージェントを作成したばかりなので、利用可能なエージェントの一覧に表示されない場合があります。エージェントは存在するため、上記のコマンドで有効化できます。

2. 次のプロンプトを使い、QA エージェントに機能のレビューを依頼します。

   ```plaintext
   issue と計画で決定した事項に照らしてフィルター機能をレビューしてください。PR にする準備はできていますか。
   ```

3. QA エージェントが作業を開始します。
4. 完了後に提供されたレポートを確認します。

## まとめと次のステップ

ワークフローに再利用可能な専門役割を追加し、その作業をレビューしました。このレッスンでは、次の作業を行いました。

- カスタムエージェントが instruction、skill、MCP tool と連携する仕組みを確認した。
- 再利用可能な品質保証プロファイルを作成して確認した。
- QA エージェントを選択し、フィルター issue に照らして findings を確認した。

実装、skill 更新、QA プロファイル、テスト、検証レポートをレビュー可能な状態にしました。次は、[機能 PR と Agent Merge にまとめます][next-lesson]。

## リソース

- [Copilot CLI 用カスタムエージェントを作成する][create-agents]
- [カスタムエージェントの設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
