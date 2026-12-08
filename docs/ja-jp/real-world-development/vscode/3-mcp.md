---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

agent mode でフィルター機能を作成しました。pull request を作成する前に、ブラウザーで実際に動作することを確認する必要があります。自分でアプリを操作する代わりに、**Playwright MCP サーバー**に接続し、Copilot に実際のブラウザーを操作させて機能をテストします。その後、ブランチを公開して PR を作成します。

この演習では、次の作業を行います。

- Model Context Protocol（MCP）と、MCP サーバーが Copilot を新しいツールで拡張する仕組みを学ぶ
- Playwright MCP サーバーをワークスペースに追加する
- Copilot にブラウザーでフィルター機能を手動テストさせる
- ブランチを公開し、フィルター作業の pull request を作成する

## Model Context Protocol（MCP）とは

agent mode はエディターの範囲外にアクセスできるようになると、さらに強力になります。Model Context Protocol（MCP）は、Copilot にその機能を提供する仕組みです。エージェントが外部ツールやサービスと通信するための標準的な方法です。

![agent mode の内部構造と、MCP サーバーや VS Code 拡張機能から提供されるツールを含むコンテキスト、LLM、ツールとの連携を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部ツールやサービスと通信する手段を提供します。MCP を使用すると、AI エージェントは外部ツールやサービスとリアルタイムで通信できます。そのため、resources を使って最新情報にアクセスし、tools を使ってユーザーに代わって操作を実行できます。

これらの tool と resource にアクセスするには MCP サーバーを使用します。MCP サーバーは AI エージェントと外部ツールやサービスの橋渡しをします。既存の API や NPM パッケージなどのローカルツールといった外部ツールとの通信を管理します。各 MCP サーバーは、AI エージェントがアクセスできる tool と resource の異なるセットを提供します。

一般的な MCP サーバーには次があります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理するための API セットにアクセスできます。新しいリポジトリの作成、既存リポジトリの更新、issue と pull request の管理などを行えます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使ったブラウザー自動化機能を提供します。Web ページへの移動、フォームへの入力、ボタンの選択などを行えます。

さまざまな tool と resource にアクセスできる MCP サーバーはほかにも多数あります。GitHub は、エコシステム内での発見と貢献を促進する [MCP registry](https://github.com/mcp) を提供しています。

> [!CAUTION]
> セキュリティに関しては、MCP サーバーをプロジェクト内のほかの依存関係と同じように扱ってください。MCP サーバーを使用する前に、ソース コードを慎重に確認し、発行元を検証し、セキュリティ上の影響を検討してください。信頼できる MCP サーバーだけを使用し、機密リソースや操作へのアクセスを許可するときは注意してください。

## MCP 設定を確認する

`.vscode/mcp.json` ファイルは、この VS Code ワークスペースで利用できる MCP サーバーを設定します。

1. codespaceで `.vscode/mcp.json` を開きます。
2. 次のように `github` サーバーがすでに設定されていることを確認します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` エントリはプロジェクト テンプレートに含まれるため、前の演習で Copilot が issue バックログを読み取れました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使用するため、ローカルにインストールするものはありません。VS Code が HTTP を介して接続し、Copilot がツールを初めて使用するときに GitHub で認証します。

## Playwright MCP サーバーを追加する

次に、2つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot が制御できるブラウザーが提供され、機能のテストに必要な環境が整います。

1. `.vscode/mcp.json` に、`github` の横に `playwright` エントリを追加します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` サーバーとは異なり、`playwright` は**ローカル** サーバーです。VS Code は `npx @playwright/mcp@latest` を実行して、ローカル環境でサーバーを起動します。`--headless` フラグは、ブラウザーを表示ウィンドウなしで実行するよう Playwright に指示します。これは、表示用デスクトップがない codespace 内で必要な設定です。

> [!NOTE]
> Tailspin Toys プロジェクトでは、エンドツーエンド テストに Playwright をすでに使用しているため、必要なブラウザーがインストール済みであることが多いです。Copilot がブラウザーがないと報告した場合は、`npx playwright install chromium` を実行して再試行します。

## サーバーを起動して信頼する

VS Code は MCP サーバーを**オンデマンド**で起動します。Copilot がサーバーのツールを初めて必要とするとき、VS Code がサーバーを起動し、信頼してよいか確認を求めます。

1. `.vscode/mcp.json` の `playwright` エントリ上部に **Start** アクションが表示されます。選択してサーバーを起動し、設定が正しいことを確認します。
2. VS Code からサーバーを信頼するか確認された場合は、設定を確認して信頼を選択し、サーバーを起動します。

手動での起動は省略可能です。省略した場合、次の手順で Copilot がツールを初めて必要とするときに、VS Code がサーバーを起動し、信頼確認を求めます。

## フィルター機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot に実際のブラウザーを操作させることができます。自分でアプリを操作して作業を確認する代わりに、エージェントがページを開き、移動し、フィルターを適用して結果を確認し、確認内容を報告します。会話を離れずに機能が期待どおりに動作することを確認する最短の方法です。

内部では、Playwright MCP サーバーはスクリーンショットではなくページの[アクセシビリティツリー][playwright-mcp-server]を使用します。エージェントは、ボタン、リンク、リスト項目などの構造化されたラベル付き要素を、支援技術と同じように解釈します。そのため、簡単な機能確認が軽量なアクセシビリティ確認にもなります。

サーバーを接続し、アプリを起動した状態で、Copilot に作成したばかりのフィルター機能をテストさせます。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバー経由でブラウザーを起動し、各手順を実行して結果を報告します。issue の受け入れ基準と照らして概要を確認します。問題がある場合はフォローアップ 質問を送るか、pull request を作成する前にコードの修正を依頼します。

> [!NOTE]
> このテストでは、アプリが `http://localhost:4321` で実行されている必要があります。開発サーバーを停止した場合は、プロンプトを送信する前に再起動してください。Copilot が Playwright MCP サーバーを初めて使用するときは、ブラウザーをダウンロードする必要があります。ブラウザーがないと報告された場合は、`npx playwright install chromium` を実行して再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開して pull request を作成する

機能が動作することを確認できたので、チームがレビューできるよう pull request (PR) を作成します。最初に `filtering-vscode` ブランチを公開します。

1. codespace の **Source Control** パネルに移動し、Copilot が変更した内容を確認します。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンを使って commit メッセージを生成します。

   ![変更内容を示す Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリに pushします。

## pull request を作成する

pull request の作成方法には、github.com や GitHub コマンド ライン インターフェイス（CLI）を使用する方法などがあります。すでに GitHub Copilot を使用しているため、Copilot に PR の作成を任せます。関連する issue を検索し、issue に紐付けた PR を作成できます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. agents dropdown で **Agent** を選択し、Copilot が GitHub ツールを使用できるようにします。
3. Copilot に PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択し、Copilot が情報を収集して操作を実行できるようにします。GitHub tool を初めて使用するときは、GitHub の認証を求められる場合があります。指示に従ってアクセスを許可してください。
5. Copilot が issue を検索し、正しい issue を見つけて PR を作成する様子を確認します。
6. Copilot が生成したリンクを選択して pull request を確認します。**まだ mergeしないでください**。

## まとめと次のステップ

お疲れさまでした。この演習では、次の作業を行いました。

- Model Context Protocol（MCP）と、MCP サーバーが Copilot を新しいツールで拡張する仕組みを学習した
- Playwright MCP サーバーをワークスペースに追加した
- ブラウザーでフィルター機能を手動テストし、公開前に動作を確認した
- ブランチを公開し、フィルター作業の pull request を作成した

MCP サーバーを使って機能を*テスト*しましたが、MCP は Copilot を拡張する方法の 1つにすぎません。次に、アクセシビリティレビューなどの重点的なタスクを効率化する[カスタムエージェントを作成][next-lesson]しましょう。

## リソース

- [MCP とは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
