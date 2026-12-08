---
title: "実世界の開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完全なアプリケーション、共有バックログを使って、ソフトウェア開発ライフサイクル全体で GitHub Copilot を活用します。変更の計画、コードの作成、動作のテスト、pull request のレビュー、エージェントによる作業管理を反復的に行います。

## シナリオ

Tailspin Toys は、開発者向けテーマのボードゲーム向けクラウドファンディングを提供する架空の企業です。チームのバックログには、フィルターやページネーションの機能要件に加えて、アクセシビリティやコーディング標準などの品質改善項目が GitHub issueとして登録済みです。これらの issue を使って作業を進めます。

## 環境を選択

GitHub Copilot は作業場所を問わず利用できます。構築方法に合った環境を選択してください。各ワークショップは独自のセットアップから始まり、共通の Tailspin Toys シナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント型アシスタントを使用します。Plan モードと Autopilot モード、instruction、skill、custom agent、Playwright MCP、Agent Merge、実用的なスラッシュ コマンドを扱います。

### [GitHub Copilot app][app]

デスクトップ app で並列エージェント セッションを実行し、セッション モードを切り替え、canvas で共同作業し、GitHub issue と pull request を管理します。

### [GitHub Copilot cloud agent][cloud]

GitHub issue を非同期エージェントに割り当て、作業を案内し、進行状況を監視し、エージェントが作成した pull request をレビューします。

### [Visual Studio Code][vscode]

Visual Studio Code と GitHub Codespaces で GitHub Copilot を使用します。エディターを離れずに Copilot Chat の agent mode、MCP サーバー、custom agent を活用します。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
