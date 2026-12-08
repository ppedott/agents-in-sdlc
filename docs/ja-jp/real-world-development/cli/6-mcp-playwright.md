---
title: "レッスン 6 - Playwright MCP を使って機能を検証する"
description: "Copilot CLI で Playwright MCP を確認または設定し、ブラウザーでフィルター機能を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

前述のように、コードを書く作業にはコード作成以外の作業も含まれます。データや外部サービスを扱う必要があり、Copilot に追加の自動化を利用させることもできます。ここで MCP サーバーが役立ちます。MCP サーバーを使うと、Copilot は CLI に組み込まれた機能の範囲を超えて、さらに多くのツールとサービスを利用できます。

このレッスンでは、次の作業を行います。

- Model Context Protocol（MCP）と Copilot CLI での使用方法を理解する。
- 利用可能でない場合は Playwright MCP サーバーを追加する。
- エージェントにブラウザーを操作させ、フィルター機能を確認する。

## シナリオ

単体テストとエンドツーエンド テストは重要ですが、UI の更新を検証するには、実際に UI を操作する必要があります。Copilot に作業中の Web サイトをユーザーと同じように操作させることで、変更の自動化を強化し、更新が期待どおりに動作するという確信を高めます。

## Model Context Protocol（MCP）とは

[Model Context Protocol（MCP）][mcp-blog-post]は、AI エージェントが外部ツールやサービスと通信する手段を提供します。MCP を使用すると、AI エージェントは外部ツールやサービスとリアルタイムで通信できます。そのため、最新情報にアクセスし、ユーザーに代わって操作を実行できます。

これらの tool と resource は MCP サーバーを介してアクセスします。MCP サーバーは、AI エージェントと外部ツールやサービスの橋渡しをします。各 MCP サーバーは、AI エージェントがアクセスできる tool と resource の異なるセットを提供します。

一般的な既存 MCP サーバーには次があります。

- **[GitHub MCP Server][github-mcp]**: GitHub リポジトリ、issue、pull request を管理する API にアクセスできます。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright を使ったブラウザー自動化機能を提供します。

ほかにも多数の MCP サーバーがあります。GitHub は、エコシステム内での発見と貢献を促進する[MCP registry][mcp-registry]を提供しています。

> [!CAUTION]
> MCP サーバーは、プロジェクト内のほかの依存関係と同じように扱ってください。使用前にソース コードを確認し、発行元を検証し、セキュリティ上の影響を検討してください。

## Playwright MCP サーバーを追加する

Playwright MCP サーバーが利用できない場合は追加し、Copilot がユーザーと同じように Web サイトを操作できるようにします。

> [!NOTE]
> Playwright MCP が Copilot CLI にすでに設定されている場合は、セットアップ手順を省略して次のセクションに進んでください。

1. Codespace に戻ります。
2. Copilot CLIで次のコマンドを入力し、MCP サーバー追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. name に `playwright` を入力し、<kbd>Tab</kbd>キーを押します。
4. <kbd>Enter</kbd>キーを押してサーバータイプ **STDIO** を確認し、<kbd>Tab</kbd>キーを押します。
5. 次を **Command** ダイアログに貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) を押して、新しい MCP サーバーを保存します。
7. <kbd>Esc</kbd>キーを押して MCP ダイアログを終了します。

## Copilot に Playwright経由で機能を確認させる

前の手順では、機能が期待どおり動作することを手動で確認しました。ここでは、Copilot に用意されている Playwright MCP サーバーを使って同じ確認を行います。

1. 次のプロンプトを使い、Copilot に Playwright MCP サーバーを使って機能を検証させます。

   ```plaintext
   アプリを起動し、Playwright MCP を使って issue と計画に照らしてフィルターを確認してください。変更は加えず、動作する内容と動作しない内容を報告し、完了したら起動したサーバーを停止してください。
   ```

> [!NOTE]
> Copilot は通常、自分で MCP サーバーを特定できるため、明示的に指定する必要はありません。ただし、使用するツールがわかっている場合は方向を示しても問題ありません。より一貫した結果が得られ、不要な token を節約できます。

2. Copilot がブラウザーで実行する各ステップを確認し、機能が動作するか確認します。
3. レポートを読み、すべてが期待どおりに動作することを確認します。

Copilot はサーバーを起動し、Playwright を使って Web サイトを操作し、サーバーを停止してレポートを提供します。

## まとめと次のステップ

お疲れさまでした。Copilot CLIから Playwright MCP サーバーを使用して、実際のブラウザーで機能を確認しました。まとめると、次の作業を行いました。

- Model Context Protocol（MCP）と Copilot CLIでの使用方法を学習した。
- 利用可能でない場合は Playwright MCP サーバーを追加した。
- エージェントにブラウザーを操作させ、フィルター機能を確認した。

次は、skill とブラウザー tool を専門的な役割で組み合わせる[QA カスタムエージェントを作成][next-lesson]します。

## リソース

- [MCP とは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP サーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
