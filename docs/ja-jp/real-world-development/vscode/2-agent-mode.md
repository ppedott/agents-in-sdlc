---
title: "演習 2 - Copilot Agent Mode を使った新機能の追加"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの最も簡単な更新でも、通常は複数のファイルを変更し、テストの実行などの操作が必要です。開発者の作業では、必要なファイルをすべて特定し、変更を加え、テストを実行し、デバッグし、見落としたファイルを確認し、さらに更新する必要があります。作業はそれだけで終わりません。

ここで Copilot Agent Mode が役立ちます。

Copilot Agent Mode は、IDE 内でより自律的に動作するよう設計されています。開発者と同じように、既存のプロジェクト構造を調査し、必要な更新を実行し、テストなどのタスクを実行し、検出した問題を自動的に修正します。Agent Mode を使ってサイトに新機能を追加する方法を確認します。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なるエクスペリエンス向けに設計されています。agent mode は IDE 内でタスクを実行し、迅速なフィードバックと対話を可能にします。cloud agent はペア プログラマーとして非同期で作業し、issue と pull request を介してチーム メンバーと連携します。

この演習では、次の方法を学習します。

- Copilot Agent Mode がプロジェクトを調査し、関連ファイルを特定し、調整された変更を加える方法
- GitHub Copilot Agent Mode が UI とデータ層にまたがる新機能を実装する方法
- コードベースに mergeする前に、Copilot Agent Mode が生成した変更とテストをレビューする方法

## シナリオ

ゲームの一覧が増えたため、ユーザーがカテゴリとパブリッシャーで絞り込めるようにします。前の演習ですでに publishers helper を追加したため、ここでは残りのデータ層、UI、テストを Copilot Agent Mode で完成させます。

## Tailspin Toys Web サイトを実行する

変更を加える前に、Tailspin Toys のサイトを確認して現在の機能を理解します。

このサイトは、開発者テーマのボードゲーム向けクラウドファンディング プラットフォームです。ゲームを一覧表示し、その詳細を表示できます。このサイトは単一の Astro アプリで、ビルド時にページを静的 HTML としてレンダリングします。ページはフロントマターから Drizzle ORM を介してローカル SQLite データベースを直接照会します。独立したバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータ アクセス helper は `src/lib/` にあり、標準 DOM API を使用する小さなスコープの Astro `<script>` を使って対話機能を追加します。

### サイトを起動する

サイトの実行を簡単にするため、単一の Astro 開発サーバーを起動する `npm run dev` タスクがあります。次の手順で GitHub Codespace から実行できます。

1. codespace に戻ります。前の演習が完了していれば、`main` ブランチにいるはずです。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、Codespace 内に新しいターミナル ウィンドウを開きます。
3. このフィルター作業用の新しいブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行してサイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備が完了すると、次のような URL を示すバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くためのダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナル内の Astro サーバー アドレス `http://localhost:4321` を選択してサイトを開きます。

> [!NOTE]
> Codespace を使用する場合、Codespace ターミナルで localhost URL のリンクを選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的にリダイレクトされます。このプライベート トンネル経由で codespace 内の Web サーバーにアクセスします。

### サイトを確認する

サイトが起動したら、機能を確認します。主な機能は次のとおりです。

- **Home Page**: ボードゲームのタイトル、画像、説明を一覧表示します。
- **Game Details Page**: ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリなどの詳細を含む詳細ページが開きます。

## Copilot を使ってバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、クリーンな会話を開始します。モードとモデルの選択は演習ごとに異なります。重要な箇所で指定します。

最初のサイト実装は機能していますが、新しい機能を追加して改善します。まずバックログを確認します。テンプレートからプロジェクトをセットアップしたとき、issue のバックログが自動的に作成されています。GitHub Copilot に項目を表示させます。

1. Chat ビューの agents dropdown から **Agent** を選択します。**Agent** エージェントは、複数ファイルにまたがる変更を自律的に計画・実装し、ターミナル コマンドを実行し、ツールを呼び出します。

   ![Chat ビューの agent ピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップ作成者は特定のモデルを推奨するものではありません。このワークショップを作成したとき、Claude Sonnet 4.5 を使用したため、その手順を含めています。エクスペリエンスを安定させるため、受け取るコード提案が比較的一貫することを期待しています。ただし、LLM は確率的に動作するため、提案がワークショップの説明と異なる場合があります。これは正常かつ想定された動作です。

> [!NOTE]
> LLM は確率的に動作するため、Copilot が異なる MCP コマンドを使用する場合があります。それでもタスクを完了できるはずです。

3. 次のプロンプトを Copilot に送信して、issue バックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての issue を一覧表示するコマンドを実行します。
5. 生成された issue の一覧を確認します。

Copilot が、ユーザーに最も役立つと思われる項目に基づいて一覧を優先順位付けする様子を確認します。

## instruction files を確認する

エージェントにコード生成を開始させる前に、作業のコンテキストを Copilot に提供する instruction file を確認するのに適しています。[user interface (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) ファイルを使用します。サイトへの機能追加を進めるためのコンテキストが含まれています。

1. codespaceで `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加を進めるための全体的なガイダンスを確認します。次の内容が含まれています。
   - アーキテクチャの概要
   - コンポーネント設計、テスト可能性、アクセシビリティに関する原則
   - 次を含む、さまざまなファイル種別向け instruction filesへのリンク
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> instruction files を使うと、他の instruction filesやプロジェクト内のファイルを参照できます。パスは instruction file の場所を基準にします。これにより再利用が可能になり、複雑な instruction を管理しやすい小さな単位に分割し、例やテンプレートを提供できます。

## フィルター機能を実装する

フィルター機能を完成させるには、アプリケーションに少なくとも 3つの更新を加える必要があります。

- データ層 (`src/lib/`) の残りのフィルター ロジックを追加または改善する
- フィルター動作のテストを追加または更新する
- フィルター UI を導入するためにゲーム一覧ページを更新する

また、すべてをコードベースに mergeする前に、テストを実行して passさせる必要があります。Copilot Agent Mode にこれらのタスクを実行させることができます。機能を追加しましょう。

1. Copilot の現在の会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** を選択して instruction file を指定します。

   ![UI instructions file の選択例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューの agents dropdown で **Agent** が選択されたままであることを確認します。

   ![Chat ビューの agent ピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルとして **Claude Sonnet 4.5** が選択されたままであることを確認します。
5. バックログの関連 issue の要件に基づいて機能を実装するよう、次のプロンプトを Copilot に送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、目的の機能に関連するファイルを特定する様子を確認します。データ層の helper と UI、およびテストを検出し、ファイルの変更とテストの実行を開始します。

   ![Copilot がプロジェクト ファイルを調査する様子を示すスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot は、プロジェクトの調査、ファイルの変更、テストの実行など、複数のタスクを実行します。タスクやコードベースの複雑さによっては数分かかる場合があります。その間、コード エディターに **Keep** ボタンと **Undo** ボタンが表示されることがあります。Copilot の作業が完了すると、すべての変更に対して **Keep** または **Undo** を選択できるため、作業中にそれらを選択する必要はありません。

7. Copilot から求められたら、**Continue** を選択してテストを実行します。

   ![テストの実行許可を求める Copilot Chat ペインのダイアログを示すスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、一部のテストが失敗したりする場合があります。それでも問題ありません。Copilot はコード生成とテストを交互に行い、タスクを完了してエラーが検出されなくなるまで作業します。

   ![Copilot Agent Mode を使用した Chat セッション全体を示すスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 潜在的な問題について生成されたコードを確認します。

> [!CAUTION]
> Copilot またはほかの AI ツールが生成したコードは、常にレビューすることが重要です。

10. サイトが実行中のブラウザーに戻ります。新しい機能を確認します。
11. すべてが正しく動作し、コードをレビューできたら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

お疲れさまでした。この演習では、GitHub Copilot Agent Mode を使って Tailspin Toys Web サイトに新しい機能を追加する方法を確認しました。次のことを学習しました。

- GitHub Copilot Agent Mode が UI とデータ層にまたがる新機能を実装できること
- Copilot Agent Mode がプロジェクトを調査し、関連ファイルを特定し、調整された変更を加えること
- コードベースに mergeする前に、Copilot Agent Mode が生成した変更とテストをレビューすること

次は、[Playwright MCP サーバーで機能をテスト][next-lesson]し、pull request を作成します。

### ボーナス演習 - ページネーションを実装する

ゲームの一覧が増えると、ページネーションが必要になります。この演習で学習したスキルを使い、Copilot にページネーションを実装するよう依頼します。考慮事項は次のとおりです。

- 既存の instruction files を使用するなど、既存のベスト プラクティスに従う
- ユーザーがページ サイズを選択できるようにするかハードコードするか、ページネーションの実装方法を検討する
- プロンプトを作成するときに、目的の実装に必要なガイダンスを Copilot に提供する
- GitHub Copilot に変更を依頼したりコンテキストを追加したりして反復する必要がある場合があります。これは Copilot を使う場合の通常の作業フローです。

## リソース

- [Copilot の ask、edit、agent モード: 役割と使用するタイミング][choose-mode]
- [VS Code の Agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
