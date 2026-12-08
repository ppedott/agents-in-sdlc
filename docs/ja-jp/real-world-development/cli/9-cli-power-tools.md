---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュ コマンド"
description: "コンテキスト管理、モデル選択、セッション共有、省略可能な cloud delegation用のスラッシュ コマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

多くの CLI tool と同様に、GitHub Copilot CLIには操作用のスラッシュ コマンドが多数あります。これらのコマンドは高度な機能、内部情報、追加設定オプションを提供します。すでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr`などのコマンドを使用しました。ここではほかにも便利なコマンドを確認します。

このレッスンでは、次の作業を行います。

- `/context` と `/compact` を使って Copilot の会話コンテキスト管理を確認する。
- `/model` を使って利用可能なモデルを確認する。
- `/share` によるセッションのエクスポートまたは共有を理解する。
- 並列作業、worktree、cloud agent への委任の省略可能なコマンドを確認する。

## シナリオ

コアとなる CLI ワークフローを完了しました。ここでは、コンテキスト管理、モデル切り替え、セッション共有、必要に応じて[Copilot cloud agent][about-cloud-agent]に作業を委任するなど、追加機能を確認します。

## Copilot CLI のコンテキストを確認する

大規模または複雑なタスクでは、モデルの最大コンテキスト ウィンドウに達する場合があります。Copilot CLI は必要に応じて会話を自動的に圧縮し、スラッシュ コマンドで確認または手動圧縮できます。

1. Codespace に戻り、まだ開いていない場合はリポジトリ ルートから Copilot CLI を起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、system instructions、tools、messages、free spaceへのコンテキスト分割を確認します。
4. 会話を圧縮します。

   ```plaintext
   /compact
   ```

5. 再度 `/context` を入力して結果を比較します。会話がすでに小さい場合は、大きな変化がないことがあります。

> [!NOTE]
> Copilot CLI はウィンドウが満杯になるとコンテキストを自動的に圧縮します。圧縮するタイミングを選ぶ場合は `/compact` を使用します。無関係なタスクに切り替えて新しい会話を開始する場合は、`/clear` または `/new` を使用します。

## モデルを選択する

モデルごとに得意分野が異なり、開発者ごとに好みも異なります。Copilot CLI では利用可能なモデルを一覧表示し、使用するモデルを選択できます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用情報を確認します。
3. 現在のモデルを維持するか、別のモデルを選択するか、<kbd>Esc</kbd>キーを押して一覧を閉じます。

## セッションを共有する

チームで協力し、学習内容を共有すると、AI tool の利用方法を改善できます。`/share` コマンドはセッションを Markdown または HTML ファイルとしてエクスポートし、共有可能なリンクを作成するか、GitHub gist として公開できます。

1. `/help` を入力し、インストールされたバージョンの `/share` オプションを確認します。
2. このセッションを共有する場合は、目的に合う送信先を選択します。ローカルの Markdown エクスポートには `/share file` などがあります。
3. ほかのユーザーに送信したり公開したりする前に、エクスポートされた内容を確認します。セッション エクスポートにはプロンプト、応答、プロジェクトの詳細が含まれる場合があります。

リンクや gist の公開は省略可能です。チームが共有する意図のないリポジトリや会話の内容は公開しないでください。

## 省略可能: スケールアウトまたは委任

コア ワークショップは完了しました。Copilot CLI は大規模なタスク向けのコマンドも提供しています。

- `/fleet` は独立したサブタスクを subagents に分割し、並列で実行できます。
- `/worktree` は別タスク用に分離された Git worktree を作成できます。
- `/delegate` はタスクを Copilot cloud agentに委任し、非同期で作業させ、pull request を作成できます。

これらのコマンドは追加の worktreeやリモート作業を作成する場合があるため、省略可能です。試す前に、新しくスコープが明確なタスクを開始し、通常のワークフローで結果を確認してください。非同期エージェントの作業を詳しく確認する場合は、[cloud agent ワークショップ][cloud-workshop]へ進んでください。

## まとめと次のステップ

Copilot CLIでスラッシュ コマンドを使用すると、設定、セッション共有、内部動作の確認ができます。このレッスンでは、次の作業を行いました。

- `/context` と `/compact` を使って Copilot の会話コンテキスト管理を確認した。
- `/model` を使って利用可能なモデルを確認した。
- `/share` によるセッションのエクスポートまたは共有を理解した。
- 並列作業、worktree、cloud agentへの委任の省略可能なコマンドを確認した。

利用できるスラッシュ コマンドはほかにもあり、Copilot CLIで確認できることはさらにあります。最後に、[学習した内容を振り返り][next-lesson]、学習を続けるための次のステップを確認しましょう。

## リソース

- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agentの概要][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
