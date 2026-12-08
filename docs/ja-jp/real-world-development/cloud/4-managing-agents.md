---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、Copilot cloud agent に、ユーザー エクスペリエンスの改善と機能追加を目的とした 3つのタスクを依頼しました。cloud agent は非同期かつ自律的に動作するよう設計されていますが、これらのタスクを監視する機能も重要です。

GitHub.com の[agents page][agents-page]など、cloud agent に割り当てたタスクを管理できるツールが多数あります。この mission control では、pull request (PR) が開いているすべてのエージェント タスクを確認できます。実行された操作を調べ、実行中のセッションを方向付けしてガイダンスを与えることもできます。

このレッスンでは、次の作業を行います。

- agents page を確認して cloud agent のタスクを監視する。
- 実行中のセッションを方向付けして、追加機能を要求する。

## シナリオ

エージェントにハイ コントラスト モードの作成を依頼した後、チームはライト モードも追加するとよいと判断しました。サイトのスタイル更新と切り替え機能の追加はすでに進行中なので、この機能も含めるのが妥当です。ハイ コントラストだけでなくライト モードも追加するよう、エージェントの作業を方向付けます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認します。

1. [Copilot agents page](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインの両方でタスク一覧を確認します。コードベースのドキュメント更新、ゲーム変更用 API の生成、Web サイトへのハイ コントラスト モードの追加など、Copilot に割り当てたタスクが表示されます。
3. 実行中のタスクを 1つ選択します。Copilot が実行したタスクを確認します。次のような操作が含まれる場合があります。
    - リポジトリからコードをチェックアウトする
    - Copilot の作業環境を作成する
    - MCP サーバーをセットアップする
    - 割り当てられたタスクを完了するための各ステップを実行する

> [!NOTE]
> 表示されるステップは、Copilot の作業状態や採用したアプローチによって異なります。

4. 右側に表示される pull request (PR) ペインにも注目してください。監視用に PR と変更されたファイルを確認できます。

## cloud agent を方向付ける

実行中のタスクを確認できたので、ハイ コントラスト モードの作業中にライト モード切り替えも追加するよう Copilot に要求します。

1. ハイ コントラスト モードの追加に関するセッションを選択します。Copilot が使用する名前と現在の作業状態によって、タイトルは異なります。

    ![mission control のアクセシビリティ セッション画面](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業を開始したことが表示されるまで、数分間セッションを確認します。次に示すようなメッセージが表示されれば完了しています。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを追加します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![agents page の cloud agent タスクと、Copilot 作業中にセッションを方向付けるダイアログを示す画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd>キーを押してプロンプトを送信します。
5. Copilot がプロンプトを認識し、作業フローに組み込む様子を確認します。

## Copilot に作業を任せる

これまでと同様に、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行中だったステップが完了した後、新しい要求を作業フローに組み込みます。

前述のように数分かかります。ここで作業を一時停止し、これまでに学習・確認した内容を振り返るのに適しています。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視しガイドするための中心的なハブである Copilot agents page を確認しました。この mission control で、実行中・完了したすべてのタスクを追跡し、実行中の作業をレビューし、スコープの調整や追加ガイダンスの提供のために実行中のタスクを方向付けできます。

次の概念を確認しました。

- mission control と agents page を使って cloud agent のタスクを監視する方法
- 実行中のセッションを方向付けて追加機能を要求する方法

Copilot がアクセシビリティ機能の実装を完了したら、[Copilot が作成した pull request の反復改善][next-lesson]に取り組みます。

## リソース

- [Copilot agents page][agents-page]
- [カスタムエージェントの概要][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業の反復改善 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
