---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使用すると、開発ワークフロー内の特定のタスクやドメインに合わせた専門 AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルとしてエージェントを定義し、特定の作業をより効果的に実行するための instruction、ベスト プラクティス、コーディング パターン、ドメイン固有の知識を Copilot に提供できます。チームの専門知識を再利用可能なエージェントとして共有できます。[WCAG][wcag]準拠を強制するアクセシビリティ エージェント、セキュア コーディング手順に従うセキュリティ エージェント、一貫したテスト パターンを維持するテスト エージェントなどがあります。

カスタムエージェントは、プロジェクトの `.github/agents` フォルダー、またはグローバルな `~/.copilot/agents` に Markdown ファイルとして定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter があり、その後にエージェントの動作、専門知識、instruction を定義する Markdown プロンプトが続きます。

### カスタムエージェントと agent skills の比較

カスタムエージェントと[agent skills][agent-skills-concept]には論理的な重複があります。どちらも主に Markdown ファイルで定義され、AI に操作方法を指示します。両者を分ける最も明確な方法は、**カスタムエージェント**を作業者、**skills**をツールとして考えることです。

カスタムエージェントには独自のコンテキスト ウィンドウがあり、作業の一環として skills（または他のエージェント）をオーケストレーションできます。このラボでは、アクセシビリティ カスタムエージェントがアクセシビリティ ガイドラインに照らしてサイトをレビューし更新します。その作業では、pull request ワークフロー skill やテストの実行と管理を行う skill を呼び出す場合があります。

> [!NOTE]
> カスタムエージェントを作成する正解は 1つではありません。AI のほかの用途と同様に、環境やシナリオに合う方法を見つけるためにテストと反復を行ってください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みに関係なく、すべてのユーザーがクラウドファンディング プラットフォームを利用できるようにすることを目指しています。最近のフィードバックでは、テキストと背景のコントラストが不十分なため、一部のユーザーが現在のダーク テーマを読みづらいと指摘しています。このアクセシビリティ上の懸念に対応するため、デザイン チームはユーザーがオンオフできるハイ コントラスト モードの実装を要求しています。

アクセシビリティは重要な要素であるため、できるだけ速く実装する必要があります。ここでは、カスタムエージェントを使って機能を生成します。

この演習では、次の作業を行います。

- 既存のアクセシビリティ カスタムエージェントを確認する
- Copilot Chat のアクセシビリティ エージェントを使ってハイ コントラスト モードを実装する

## アクセシビリティ カスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントは、すでに作成されています。その内容を確認して、Copilot をどのようにガイドするか理解しましょう。

codespace に戻り、ターミナルを開いて `main` からアクセシビリティ作業用の新しいブランチに切り替えます（演習 3のフィルター PR とは別に管理します）。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントには、`name` と `description` を含む frontmatter が必要です。

3. 次のセクションを確認します。
   - アクセシブルな Web サイト用コードを生成する際の主要な責務
   - アクセシビリティのベスト プラクティス
   - HTML、CSS、JavaScript のコード例
   - よくある落とし穴と間違いの一覧

## Copilot Chat でカスタムエージェントを使用する

VS Code は、Copilot Chat ビュー下部の agents dropdown に `.github/agents` で定義されたすべてのカスタムエージェントを表示します。カスタムエージェントを選択すると、chat セッションをそのエージェントの instruction とツールに限定できます。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、クリーンな会話を開始します。モードとモデルの選択は演習ごとに異なります。重要な箇所で指定します。

1. Chat ビューの agents dropdown から、まだ選択されていない場合は **Agent** を選択します。

   ![Chat ビューの agent ピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. chat ビュー下部の agents dropdown を選択します。アクティブなエージェントが表示されます。既定では **default** です。
3. 使用可能なエージェントの一覧から **Accessibility agent** を選択します。
4. アクセシビリティ エージェントに次のプロンプトを送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat が作業を開始し、コードベースを調査して変更案を提示し、プロジェクト ファイルを編集します。各編集はファイル パスと確認できる diff とともに chat 内にインライン表示されます。
6. 編集が適用されると、エージェントが変更した作業セットを確認できるように **Files changed** インジケーターが更新されます。

> [!NOTE]
> この処理には数分かかる場合があります。Copilot はリポジトリに実際の変更を加えます。作業中に、Astro コンポーネント、CSS、関連テストなどの既存ファイルを編集します。

この実行中の作業は次の演習でレビューし方向付けします。

## まとめと次のステップ

このレッスンでは、特定のタスクやドメインに合わせた専門 AI アシスタントである GitHub Copilot の[カスタムエージェント][custom-agents]について確認しました。カスタムエージェントを使うと、チームの専門知識と標準を再利用可能なエージェントとして共有し、特定の種類の作業をより効果的に実行できるよう Copilot をガイドできます。

次の概念を確認しました。

- カスタムエージェントの定義方法
- Copilot Chat agent mode でカスタムエージェントを使用する方法

次に、[エージェントの作業を監視して方向付けます][next-lesson]。変更が行われるたびにレビューし、同じセッションにライト モード切り替えを追加します。

## リソース

- [カスタムエージェントの概要][custom-agents]
- [IDEでカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタムエージェント][custom-agents-vscode]
- [カスタムエージェントの設定][custom-agents-config]
- [awesome-copilot のカスタムエージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
