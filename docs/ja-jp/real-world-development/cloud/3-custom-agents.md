---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使用すると、開発ワークフロー内の特定のタスクやドメインに合わせた専門 AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルとしてエージェントを定義し、特定の作業をより効果的に実行するための instruction、ベスト プラクティス、コーディング パターン、ドメイン固有の知識を Copilot に提供できます。チームの専門知識を再利用可能なエージェントとして共有できます。たとえば、[WCAG][wcag]準拠を強制するアクセシビリティ エージェント、セキュア コーディング手順に従うセキュリティ エージェント、一貫したテスト パターンを維持するテスト エージェントなどがあります。

カスタムエージェントは、プロジェクトの `.github/agents` フォルダー、またはグローバルな `~/.copilot/agents` に Markdown ファイルとして定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter があり、その後にエージェントの動作、専門知識、instruction を定義する Markdown プロンプトが続きます。

### カスタムエージェントと agent skills の比較

カスタムエージェントと[agent skills][agent-skills-concept]には論理的な重複があります。どちらも主に Markdown ファイルで定義され、AI に操作方法を指示します。両者を分ける最も明確な方法は、**カスタムエージェント**を作業者、**skills**をツールとして考えることです。

カスタムエージェントには独自のコンテキスト ウィンドウがあり、作業の一環として skills（または他のエージェント）をオーケストレーションできます。このラボでは、アクセシビリティ カスタムエージェントがアクセシビリティ ガイドラインに照らしてサイトをレビューし更新します。その作業では、pull request ワークフロー skill やテストの実行と管理を行う skill を呼び出す場合があります。

> [!NOTE]
> カスタムエージェントを作成する正解は 1つではありません。AI のほかの用途と同様に、環境やシナリオに合う方法を見つけるためにテストと反復を行ってください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

カスタムエージェントで次の内容を確認します。

- カスタムエージェントの定義方法
- タスクをカスタムエージェントに割り当てる方法

## シナリオ

Tailspin Toys は、視覚能力や好みに関係なく、すべてのユーザーがクラウドファンディング プラットフォームを利用できるようにすることを目指しています。最近のフィードバックでは、テキストと背景のコントラストが不十分なため、一部のユーザーが現在のダーク テーマを読みづらいと指摘しています。このアクセシビリティ上の懸念に対応するため、デザイン チームはユーザーがオンオフできるハイ コントラスト モードの実装を要求しています。

アクセシビリティは重要な要素であるため、できるだけ速く実装する必要があります。この機能を生成するためにカスタムエージェントを使用します。

## アクセシビリティ カスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントは、すでに作成されています。その内容を確認して、Copilot をどのようにガイドするか理解しましょう。

codespace に戻り、アクセシビリティ カスタムエージェント ファイルを確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントには、`name` と `description` を含む frontmatter が必要です。

3. 次のセクションを確認します。
   - アクセシブルな Web サイト用コードを生成する際の主要な責務
   - アクセシビリティのベスト プラクティス
   - HTML、CSS、JavaScript のコード例
   - よくある落とし穴と間違いの一覧

## issue を作成して割り当てる

Mission control は、環境内のすべてのエージェントを操作するための中心的な場所です。Copilot cloud agent にタスクを割り当て、タスクを監視し、方向を修正したり追加のガイダンスを提供したりできます。ここでは、ハイ コントラスト モードを作成するタスクを割り当てます。

1. リポジトリに移動します。
2. issues タブを選択します。
3. **New issue** を選択して、新しい issue ダイアログを開きます。
4. **Blank issue** を選択して、新しい issue を作成します。
5. **Title** に `Add high contrast mode to website` を設定します。
6. **Description** に次の内容を設定します。

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. **Create** を選択して issue を作成します。
8. 右側で **Assign to Copilot** を選択して割り当てダイアログを開きます。
9. カスタムエージェントの一覧から **Accessibility agent** を選択します。

    ![カスタムエージェントとアクセシビリティが強調表示された cloud agent の割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドでタスクに取り組みます。

## まとめと次のステップ

このレッスンでは、特定のタスクやドメインに合わせた専門 AI アシスタントである GitHub Copilot の[カスタムエージェント][custom-agents]について確認しました。カスタムエージェントを使うと、チームの専門知識と標準を再利用可能なエージェントとして共有し、特定の種類の作業をより効果的に実行できるよう Copilot をガイドできます。

次の概念を確認しました。

- カスタムエージェントの定義方法
- タスクをカスタムエージェントに割り当てる方法

Copilot がハイ コントラスト モードの実装を進めている間、mission control から[エージェント セッションの監視と方向付け][next-lesson]に取り組めます。

## リソース

- [カスタムエージェントの概要][custom-agents]
- [organization でカスタムエージェントを使用するための準備][org-custom-agents]
- [enterprise でカスタムエージェントを使用するための準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
