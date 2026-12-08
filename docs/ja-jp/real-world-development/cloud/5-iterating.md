---
title: "演習 5: GitHub Copilot の作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー エクスペリエンスの改善と機能追加を目的に、GitHub Copilot で複数のタスクを実行しました。Copilot にコードのドキュメント追加、デザイン チームが反復改善できる関連ゲーム機能の構築、ハイ コントラスト モードとライト モード切り替えを含むアクセシビリティ機能の実装を依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックして改善を依頼しましょう。

### シナリオ

前述のとおり、生成 AI を導入しても、ソフトウェア設計と DevOps の基本原則は変わりません。生成されたコードは常にレビューし、通常の DevOps プロセスに沿って作業します。それを踏まえ、チーム全体のレビューを有効にする前に、ドキュメント作成、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot が提案した変更を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は監督なしでタスクを非同期に実行するため、安全性を維持するためのセキュリティ制約が設定されています。具体的には次のとおりです。

- Copilot はリポジトリへの読み取り専用アクセス権を持ち、書き込み権限はコードに使用するブランチのみにあります。
- cloud agent は GitHub Actions 内で実行され、作業専用の個別の一時環境を作成します。
- GitHub Actions ワークフローは、実行前に人間の承認が必要です。
- [外部リソースへのアクセスは既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。MCP サーバーも対象です。

## 生成されたドキュメントをレビューする

GitHub Copilot cloud agent が生成した最初の pull request (PR)、つまりコードへのドキュメント追加から確認します。このタスクでは、GitHub.com の標準 PR インターフェイスを使用します。

> [!NOTE]
> PR を確認すると、GitHub Copilot がファイアウォールによりブロックされたという警告が表示される場合があります。これは**想定された動作**です。既定では、外部 MCP サーバーへの呼び出しを含む外部リソースへのアクセスが Copilot に制限されるためです。必要に応じて、[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して、pull request の一覧を開きます。
3. **Add missing documentation** またはそれに相当する、より具体的なタイトルの pull request を開きます。

> [!NOTE]
> Copilot がまだタスクに取り組んでいる場合、pull request に **[WIP]** フラグが付いています。その場合は、Copilot が作業を完了するまで待ちます。数分かかる場合があるため、休憩するか、これまでに学習した内容を振り返ってください。

4. pull request の準備が完了したら、**Files changed** タブを選択して変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく作成された TSDoc ドキュメント コメントやその他のドキュメントを含む、更新されたコードを確認します。正確な変更内容は異なる場合があります。

    変更を確認するときは、TSDoc ドキュメント コメント、TypeScript の規約、コメントヘッダーを探します。これらは演習 2 の冒頭で確認したカスタム instruction files から得られます。

6. 更新内容をレビューし問題がなければ、**Conversation** タブに戻って下にスクロールします。
7. 一部のワークフローが承認待ちになっているインジケーターが表示されます。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する画面](../../../_images/shared-approve-workflows.png)

9. ワークフローが pull request のチェック セクションにキューされます。問題がなければ、単一の Astro アプリのプロジェクト チェックが pass になるはずです。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

pull request 上で Copilot を使う作業は、一方通行ではありません。チーム メンバーと同じように、pull request のコメントまたはコードのインライン コメントで Copilot をタグ付けできます。Copilot はこれらのコメントを確認し、新しいセッションを開始して対応します。結果は非決定的であるため、依頼するテキストを規定することはできません。Copilot に更新を依頼する例は次のとおりです。

- 各コード ファイルの先頭に、役割を簡潔に説明するコメントヘッダーを追加する。
- TypeScript ファイルと Astro ファイルに TSDoc ドキュメント コメントを追加する。
- Astro アプリの構造を説明する README を作成する。

1. 生成されたドキュメントに対する変更を依頼するコメントを追加し、ほかのユーザーと同じように **@copilot** をタグ付けします。上記の例またはコードベースで希望するほかのドキュメント改善案を使用できます。
2. **View Session** を選択して、Copilot の作業を確認します。Copilot が更新のために新しいセッションを開始する様子を確認できます。
3. **Back to pull request** を選択して pull request に戻ります。

    ![pull request に戻る画面](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、pull request に新しい commit が追加されます。
5. **Files changed** タブを選択して変更をレビューします。

問題がないと判断できるまで反復を続けて構いません。問題がなければ、ドラフト PR を ready に変更して `main` ブランチに merge できます。

![PR をレビュー可能な状態に変更する画面](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲームの詳細ページに関連ゲームを表示する issue を解決するために Copilot が生成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** またはそれに相当する、より具体的なタイトルの PR を選択します。
4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 更新内容をレビューし問題がなければ、**Conversation** タブに戻って下にスクロールします。
6. 一部のワークフローが承認待ちになっているインジケーターが表示されます。
7. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する画面](../../../_images/shared-approve-workflows.png)

8. ワークフローが pull request のチェック セクションにキューされます。問題がなければ、単一の Astro アプリのプロジェクト チェックが pass になるはずです。完了まで数分かかる場合があります。
9. **省略可能:** Codespace でこのブランチに切り替え、関連ゲーム機能を手動でテストできます。Codespace に移動し、ターミナルを開いて次のコマンドを実行します（`<branch-name>` は Copilot が作成したブランチ名に置き換えてください。たとえば **copilot/fix-8**）。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot は関連ゲーム機能を構築しました。これまでと同様に、Copilot cloud agent と反復的に連携して更新を依頼できます。たとえば、表示する関連ゲームの数を調整したり、コメントヘッダーと TSDoc ドキュメント コメントを追加したりするよう依頼できます（このタスクはカスタム命令を更新する**前**に割り当てたことを忘れないでください）。これまでと同じように、**Conversation** タブに新しいコメントを追加して依頼でき、その内容は Copilot に通知され、新しいセッションが開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ用のカスタムエージェントで実装されたアクセシビリティ機能をレビューします。この PRには、演習 3で割り当てたハイ コントラスト モードと、演習 4で mission control から要求したライト モードの両方が含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** またはそれに相当する、より具体的なタイトルの PR を選択します。

> [!NOTE]
> Copilot がまだタスクに取り組んでいる場合、pull request に **[WIP]** フラグが付いています。その場合は、Copilot が作業を完了するまで待ちます。数分かかる場合があります。

4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 実装をレビューし、特に次の点に注目します。
   - モードを切り替えるトグル UI コンポーネント
   - ユーザー設定を保持するための local storage の使用
   - ハイ コントラスト モードとライト モードの CSS またはスタイル変更
   - アクセシビリティ属性（ARIA ラベル、キーボード ナビゲーションなど）
   - モード切り替えを管理する JavaScript/TypeScript コード

6. 更新内容をレビューし問題がなければ、**Conversation** タブに戻って下にスクロールします。
7. 一部のワークフローが承認待ちになっているインジケーターが表示されます。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する画面](../../../_images/shared-approve-workflows.png)

9. ワークフローが pull request のチェック セクションにキューされます。問題がなければ、単一の Astro アプリのプロジェクト チェックが pass になるはずです。完了まで数分かかる場合があります。
10. **省略可能:** Codespace でこのブランチに切り替え、アクセシビリティ機能を手動でテストできます。Codespace に移動し、ターミナルを開いて次のコマンドを実行します（`<branch-name>` は Copilot が作成したブランチ名に置き換えてください）。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    アプリケーションを起動し、ブラウザーでハイ コントラスト モードとライト モードの切り替えをテストして、期待どおりに動作し、ページの再読み込み後も設定が保持されることを確認します。

カスタムアクセシビリティ エージェントが、アクセシビリティのベスト プラクティスに沿って Copilot に機能を実装させる上で役立ったことに注目してください。アクセシビリティ上の懸念や改善点がある場合は、前の PR と同じようにコメントで **@copilot** をタグ付けして更新を依頼できます。

## 省略可能な演習 - 委任を継続する

cloud agent は、実際のバックログ項目を任せて開発者がほかの作業に集中できる場合に、最も効果的です。習慣を定着させるために、リポジトリにいくつかの issue を追加し、Copilot に割り当ててみてください。次のようなアイデアがあります。

- ゲームの詳細ページにバックリストへの関心を示すフォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データ アクセス helper に入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。これらのレッスンで、次の作業を行いました。

- このリポジトリに含まれるカスタム instruction files を**確認**し、後で cloud agent の出力への影響を確認できるようにしました。
- issue を **Copilot cloud agent に割り当て**、環境のセットアップ、計画、非同期実行を確認しました。
- アクセシビリティ用の**カスタムエージェントを作成して使用**し、ハイ コントラスト モードとライト モード切り替えを追加しました。
- アクセシビリティ セッションを実行中に監視・方向付けするため、**Copilot agents page を mission control として使用**しました。
- **cloud agent の pull request をレビューして反復改善**し、`@copilot` をタグ付けして変更を依頼し、ワークフローを承認しました。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。さらに確認する場合は、ここで実践した内容を補完するほかのハーネスがあります。

- 🖥️ **[VS Code ハーネス](../../vscode/)** - IDE から Copilot Chat の agent mode と MCP 統合を確認します。
- 💻 **[CLI ハーネス](../../cli/)** - Plan モードと Autopilot モード、agent skills、カスタム QA エージェント、Playwright MCP、Agent Merge、cloud agent に戻る省略可能な `/delegate` ブリッジを使用して、ターミナルからレビュー済みの変更を 2つ作成します。

自分のリポジトリでは、次のアイデアを試してください。

- リファクタリングやテスト カバレッジに関する issue を cloud agent に割り当てる。
- 別のドメイン用のカスタムエージェントを作成する。
- 別のスタック用に `copilot-setup-steps.yml` をセットアップする。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントの概要][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent ファイアウォールの設定][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
