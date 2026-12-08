---
title: "レッスン 2 - 星評価を追加する: クイック ウィン"
description: "Copilot CLI を使ってゲームカードを小さく変更し、転送されたブラウザーで確認し、最初の pull request として mergeします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI をインストールして会話を試したので、次はプロジェクトに最初の変更を加えます。変更は小さくします。ゲームにはすでに星評価がデータに保存されていますが、ホーム ページのゲームカードにはまだ表示されていません。エージェントに既存の評価を表示させ、変更を確認し、最初の pull request として mergeします。

このレッスンでは、次の作業を行います。

- feature branch で Copilot と、対象を絞った会話を開始する。
- エージェントにプロジェクトへの小さな変更を依頼する。
- `/diff` を使って変更をレビューする。
- アプリを起動し、転送されたブラウザーで変更を確認する。
- 最初の pull request を作成して mergeする。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、ゲームの詳細ページにはすでに表示されています。ただし、ホーム ページのゲームカードにはタイトル、カテゴリ、パブリッシャー、説明しか表示されません。ウォームアップとして、エージェントに既存の評価を各カードへ表示させます。小さく独立した変更なので、最初のセッションに適しています。

## 会話の構造

**会話**は、タスクに対して Copilot CLI と作業する場所です。Copilot app とは異なり、通常の CLI 会話は専用の worktree を作成せず、ターミナルで現在チェックアウトされているリポジトリと Git ブランチを使用します。保存された会話に戻ると同じ対話を続けられますが、ファイルとブランチはディスク上の通常の Git 状態として残ります。

会話では、次の 3つの情報を確認できます。プロンプトとエージェントの応答、エージェントがファイルを調査・編集する tool の操作、`/diff`で確認できる変更です。

## 会話を開始して変更を依頼する

新しい会話を開始して機能の実装を始めましょう。

1. Codespace に戻ります。
2. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
3. Copilot を起動していない場合は、次のコマンドを使用します。

   ```bash
   copilot --yolo
   ```

4. スラッシュ コマンド `/new` を使用して <kbd>Enter</kbd>キーを押し、新しいセッションが開始されたことを確認します。
5. 次のプロンプトを使用して変更を依頼します。

   ```plaintext
   リスト ページのゲームカードに、各ゲームの starRating を 5点満点で表示してください。rating が null の場合は "No rating yet" と表示します。カードのレイアウトはそのままにし、テストを追加して関連するチェックを実行してください。
   ```

Copilot はプロジェクトを調査し、ゲームの詳細を表示するファイルを特定し、必要なコードを作成します。これで、Copilot CLI を使って新機能を追加できました。

## diff を確認する

すべての AI 生成変更は、たとえ小さな変更でも merge前にレビューが必要です。ここで Copilot CLI 内から変更を確認しましょう。

1. `/diff` を入力し、変更されたファイルをすべて確認します。
2. rating が存在する場合は数値の評価がゲームカードに表示され、`starRating`が `null` の場合は `No rating yet` が表示されることを確認します。
3. テストで両方の状態がカバーされていることを確認します。
4. Copilot が実行したチェックの結果を確認し、失敗があれば修正を依頼します。
5. レビューが完了したら、<kbd>Esc</kbd>キーを押して diff画面を終了します。

> [!NOTE]
> ほかの生成 AI ツールと同様に Copilot は確率的で決定的ではないため、生成されるコードは毎回完全には一致しません。特定の実装を求めず、動作をレビューしてください。

## 変更を確認する

コードを読んだだけでは、実際に動作するとは限りません。Copilot に Web サイトを起動させ、Codespaces が転送するブラウザーで更新されたユーザー インターフェイス（UI）を確認しましょう。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   星評価の変更をブラウザーで確認できるようアプリを起動してください。URL を知らせ、サーバーは起動したままにしてください。
   ```

2. Codespaces がポート `4321` を利用可能と報告したら、**Open in Browser** を選択します。
3. ゲームカードに 5点満点の評価が表示されることを確認します。
4. Copilot に戻り、起動したサーバーの停止を依頼します。

   ```plaintext
   起動した開発サーバーを停止してください。
   ```

## 最初の pull request を作成して mergeする

機能を作成できました。新しいコードをプロジェクトに mergeするため、pull request (PR) を作成します。

1. デフォルト エージェントに変更の commit を依頼します。

   ```plaintext
   レビュー済みの星評価の変更を、適切な commit メッセージで commitしてください。
   ```

2. `/pr create` を入力します。Copilot CLI は PR を作成するときに既存の commit を pushし、PR URL を表示します。
3. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、Copilot CLI が表示した URL を選択して PR を開きます。
4. 変更されたファイルとチェックを確認します。
5. 準備ができたら **Merge pull request** を選択し、mergeを確認します。
6. Codespace に戻り、`/exit`で Copilot CLI を終了します。
7. ローカルの `main` を更新します。

   ```bash
   git checkout main
   git pull
   ```

## まとめと次のステップ

お疲れさまでした。GitHub Copilot CLI を使って最初の変更を shipできました。具体的には、次の作業を行いました。

- feature branch で Copilot と、対象を絞った会話を開始した。
- エージェントにゲームカードへの小さな変更を依頼した。
- `/diff` を使って変更をレビューした。
- アプリを起動し、転送されたブラウザーで星評価を確認した。
- 最初の pull request を作成して mergeした。

次は、[フィルター issueから開始し、Plan モードと Autopilot モード][next-lesson]を使って、より大きな機能を構築します。

## リソース

- [GitHub Copilot CLI の概要][about-copilot-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
