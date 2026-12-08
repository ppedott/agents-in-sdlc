---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム命令][previous-lesson] |
|:--|

技術的負債に悩む組織はほとんどありません。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がないためバックログに残っている機能要求などがあります。GitHub Copilot の cloud agent は、コードの更新や機能追加などのタスクを自律的に実行します。エージェントが作業を完了すると、人間の開発者がレビューできるドラフト PR を作成します。これにより、退屈なタスクを任せて開発を加速し、開発者は全体像に集中できます。

Copilot cloud agent で次の内容を確認します。

- コード生成用の環境をカスタマイズする方法
- 操作を安全に実行する方法
- スコープが明確な issue が重要である理由
- issue を Copilot に割り当てる方法

## シナリオ

Tailspin Toys には解決したい技術的負債があります。最初のバージョンを作成した請負業者がドキュメントを適切な状態にしていないため、ドキュメントはほとんど存在しません。最初のステップとして、アプリケーション内のすべてのエクスポートされた関数に TSDoc ドキュメント コメントを追加することを求めています。

また、デザイン チームはゲームの発見しやすさを改善する準備を進めています。各ゲームの詳細ページで関連ゲーム、つまり同じカテゴリの他のタイトルを表示し、ユーザーがブラウズを続けられるようにします。現時点では洗練された実装は不要で、UX の受け入れテストに使用できるものが必要です。これは現在のブロッカーですが、他の issue の方が優先度が高い状態です。

これらは、優先度が下がりがちなタスクの例であり、Copilot cloud agent に割り当てるのに適しています。Copilot cloud agent は、開発者が他の作業に集中できる間、これらを非同期で実行します。その後、Copilot の作業をレビューして期待どおりか確認できます。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じようにバックグラウンドでタスクを実行できます。人間の開発者と連携する場合と同様に、[GitHub issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など、複数の方法があります。割り当てると、Copilot は進行状況を追跡するドラフト pull request を作成し、環境をセットアップしてタスクを開始します。セッションの実行中または完了後に確認できます。提案された解決策をレビューできる状態になると、pull request でタグ付けされます。

## スコープが明確な instruction が重要な理由

GitHub Copilot にも、考える作業を省略することはできません。一見単純な操作でも、詳細を確認すると複雑になる場合があります。[Copilot cloud agent に割り当てるタスクのスコープを慎重に設定][cloud-agent-best-practices]してください。AI ペア プログラマーとして扱い、段階的に作業し、学び、試験し、その過程で調整します。生成 AI を追加しても、ソフトウェア開発の基本原則は変わりません。

## このリポジトリのカスタム命令

前の演習では、カスタム命令と Copilot を導く仕組みについて説明しました。カスタム命令の実習を完了している場合は、`.github/copilot-instructions.md` の動作を確認済みです。まだ完了していない場合は、ここで簡単に確認してください。Copilot cloud agent に作業を割り当てる前に、このリポジトリに含まれる instruction files を読み取り専用で確認し、後で影響を見分けられるようにします。

リポジトリの GitHub web UI または実行中の codespace で、次のファイルを開きます。

- `.github/copilot-instructions.md` - **Code standards** セクション、特に TypeScript の規約と TSDoc ドキュメント コメントに関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md` - instruction の適用範囲を `**/*.test.ts` ファイルに設定する `applyTo` frontmatter を確認します。

次のセクションで `Code lacks documentation` issue を cloud agent に割り当てたら、生成される pull request に含まれる TSDoc ドキュメント コメント、TypeScript の規約、コメントヘッダーを確認します。これらは instruction files から得られます。この内容は、後の演習で pull request をレビューするときにも確認します。

## Copilot cloud agent 用の開発環境をセットアップする

コードを作成するには、通常は特定の環境とセットアップ スクリプトが必要です。タスクを Copilot に割り当てる場合も同様で、Copilot はソフトウェアエンジニアと同じように作業を実行します。

cloud agent は作業環境に [GitHub Actions][github-actions] を使用します。[特別なセットアップ ワークフロー][setup-workflow]を作成して、この環境をカスタマイズできます。このワークフローは `.github/workflows/copilot-setup-steps.yml` に設定し、Copilot が作業を開始する前に実行します。これにより、必要な開発ツールと依存関係にアクセスできます。このラボでは学習を円滑に進めるため、セットアップが事前に構成されています。Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー バイナリ、単一の Astro アプリ用に移行およびシード済みの SQLite データベースへのアクセスを Copilot に提供します。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *使用する手順*に必要な最小権限を設定します。Copilot には操作用の専用トークンが提供されます。
    permissions:
      # セットアップ手順でリポジトリをクローンする場合など、依存関係をインストールするには `contents: read` 権限が必要です。セットアップ手順でクローンしない場合、手順完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js（このアプリは現在 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテストで使用できるよう、ローカル SQLite データベースを移行してシードします。
      - name: Set up the database
        run: npm run db:setup
```

これは通常の GitHub workflow ファイルに見えますが、重要な点があります。

- `copilot-setup-steps` という単一のジョブが含まれています。Copilot が pull request の作業を開始する前に、このジョブは GitHub Actions で実行されます。
- リポジトリの **Actions** タブからワークフローを手動で実行できる `workflow_dispatch` トリガーがあります。Copilot を待たずに、ワークフローが正常に実行されるかテストする場合に便利です。

## ドキュメントを追加する

ドキュメントの重要性は誰もが理解していますが、多くのプロジェクトでは情報が古いか、ドキュメントが存在しません。この種の技術的負債は放置されがちで、生産性を低下させ、コードベースの保守や新しい開発者の参加を難しくします。幸い、Copilot はドキュメント作成に優れているため、Copilot cloud agent に割り当てるのに適した issue です。バックグラウンドで必要なドキュメントを生成します。後の演習で作業をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue ダイアログを開きます。
4. **Blank issue** を選択して、新しい issue を作成します。
5. **Title** に `Code lacks documentation` を設定します。
6. **Description** に次の内容を設定します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して issue を作成します。
8. 右側で **Assign to Copilot** を選択して割り当てダイアログを開きます。

  ![issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

  ![Copilot の割り当ての詳細画面](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルの、新しく生成された pull request (PR) を開きます。一覧に新しい PR が表示されない場合は、しばらく待ってからブラウザー ウィンドウを更新します。
12. 数分後、Copilot が todo リストを作成しているはずです。

> [!NOTE]
> Copilot の todo リストが PR に表示されるまで数分かかる場合があります。Copilot は環境を作成し（前述のワークフローを実行）、プロジェクトを分析して、問題への最適なアプローチを決定しています。

13. リストと実行予定のタスクを確認します。
14. pull request のタイムラインを下にスクロールすると、Copilot が issue の作業を開始したという更新が表示されます。
15. **View session** ボタンを選択します。

  ![Copilot セッションの表示画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターが表示されない場合は、ウィンドウを更新する必要があります。

16. ライブ セッションをスクロールして、Copilot がどのように問題を解決するか確認できます。コードを調査し、状態を理解し、考えて適切な計画を決定し、コードを作成します。

この作業には通常数分かかります。Copilot cloud agent の主な目的の 1つは、タスクを非同期で実行して開発者が他の作業に集中できるようにすることです。Copilot cloud agent に別のタスクを割り当て、アプリケーションに機能を追加するコード作成に取り組むことで、この機能を活用します。

## ゲームの詳細ページに関連ゲーム セクションを追加する

前述のように、GitHub Copilot cloud agent の利点は作業を分担できることです。デザイン チーム向けに関連ゲーム セクションを追加する作業は、それほど時間がかからないかもしれませんが、その時間をほかのタスクに使うこともできます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue ダイアログを開きます。
4. **Blank issue** を選択して、空のテンプレートを使用します。
5. **Title** に `Show related games on the game details page` を設定します。
6. **Description** に次の内容を設定します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して issue を作成します。
8. 右側で **Assign to Copilot** を選択して割り当てダイアログを開きます。

  ![issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

しばらくすると、Copilot が作業中であることを示す 👀 が issue の最初のコメントに表示されます。

![Copilot が issue の作業中であることを示す目の絵文字を使用している画面](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2番目のリクエストを実行中です。Copilot cloud agent はソフトウェア エンジニアと同じように動作するため、常に監視する必要はありません。完了した時点でレビューしてください。ここでは、custom agents の作成と使用に取り組みます。

## まとめと次のステップ

このレッスンでは、[GitHub Copilot cloud agent][copilot-agents]について確認しました。cloud agent を使うと、issue を Copilot に割り当てて非同期に作業させることができます。技術的負債への対応、新機能の作成、あるフレームワークから別のフレームワークへの移行支援に Copilot を使用できます。

次の概念を確認しました。

- コード生成用の環境をカスタマイズする方法
- 操作を安全に実行する方法
- スコープが明確な issue が重要である理由
- issue を Copilot に割り当てる方法

cloud agent がバックグラウンドで作業する間、custom agents の作成と使用に取り組めます。[Copilot cloud agent は MCP サーバーを使用][cloud-agent-mcp]でき、カスタム命令を利用できます。これらは前の演習で確認しました。

## リソース

- [Copilot cloud agent の概要][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
