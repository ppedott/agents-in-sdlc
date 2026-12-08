---
title: "レッスン 4 - カスタム instruction で Copilot をガイドする"
description: "リポジトリ instructions を確認し、ドキュメント標準を追加して、フィルターコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときには、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合、そのガイダンスを Copilot が利用できるようにします。[instruction files][instruction-files]は、必要なコードだけでなく、コードをどのように構造化するかを記述します。フィルター機能を構築したため、Copilot が使用した instruction を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次の作業を行います。

- リポジトリ instructions とパス スコープの instruction files がエージェントにどのように伝わるかを確認する。
- instruction file を更新してコーディング標準に従わせる。
- instruction files がコードに与える影響を確認する。

## シナリオ

優れた開発チームには、開発手順に関するガイドラインと要件があります。Tailspin Toys では、次の方針を定めています。

- コメントはコードを言い換えるのではなく、意図や自明でない判断を説明する。
- `db/` と `src/lib/` 内のエクスポートされた関数は、目的、引数、戻り値を TSDoc/JSDoc で文書化し、存在する場合は注入可能な `db` 引数も含める。
- 再利用可能な Astro コンポーネントは `Props` の契約を文書化し、関連コードが変更されたらコメントも最新に保つ。
- 既存のフォーマットと lint ガイダンスを維持する。

instruction files を使用して、Copilot が示されたプラクティスに沿ってタスクを実行できるよう、必要な情報を提供します。

## Instruction files

カスタム instruction を使うと、Copilot にコンテキストと好みを提供できるため、コーディング スタイルや要件を理解しやすくなります。この強力な機能は、より適切な提案やコード スニペットの生成にも役立ちます。コーディング規約、ライブラリ、好むコメントの種類などを指定できます。リポジトリ全体または特定のタスク向けファイル種別に instruction を作成できます。

instruction filesには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送られる単一の instruction file です。このファイルには、ほとんどのリクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` ファイルは、特定の言語、ファイル種別、タスク向けのガイドラインを提供します。

> [!NOTE]
> その他の instruction フォーマットとサポート状況は環境によって異なります。特定のフォーマットに依存する前に、[カスタム instruction のサポート リファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム instruction filesを確認する

スターター プロジェクトには、一連の instruction filesがあらかじめ含まれています。変更前に既存の内容を確認し、その影響を把握しましょう。

1. Codespace に戻ります。
2. Codespaces エディター（ターミナルではない）で `.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡単な説明とコーディング ガイダンスを確認します。このリポジトリで Copilot と行うすべてのやり取りにこれらの instruction が適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データ層、テストなどの instruction があることを確認します。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドに注目してください。この glob は、instruction を適用するファイルを決定します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction filesや既存のプロジェクト ファイルへのリンクを確認します。これにより、大規模な instruction セットを再利用可能な小さなセットに分割し、Copilot に参照例を示せます。

## チームのガイダンスに合わせて instruction filesを更新する

すでに作成されているファイルは良い出発点ですが、不足している部分があります。コアとなる `copilot-instructions.md` ファイルを変更し、新しく生成する TypeScript に TSDoc コメントを追加します。

1. `.github/copilot-instructions.md`で、**Code formatting guidance**というセクションを探します。通常は 35行付近です。
2. 次の行を最後の箇条書きとして追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新されたガイダンスを使用する

Copilot CLI は会話開始時にリポジトリ instructions を読み込みます。更新された instruction を保存したら、フィルター会話を終了して再開し、機能コンテキストを失うことなく新しいガイダンスを読み込ませます。

1. フィルター会話が開いている場合は、`/exit` を入力して閉じます。Copilot CLI は会話を自動保存します。
2. リポジトリ ルートの `game-filters-cli` ブランチから、保存された会話を再開します。

   ```bash
   copilot --resume
   ```

   プロン​​プトが表示されたらフィルター会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に更新されたガイダンスを適用するよう依頼します。

   ```plaintext
   instruction とコード ガイダンスを更新しました。このガイダンスに合わせて、生成したコードを更新してください。
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しく生成された TSDoc コメントがコードを正確に説明していることを確認します。

## まとめと次のステップ

このプロジェクトの instruction filesから Copilot がコンテキストを取得する仕組みを確認し、機能に新しい標準を適用しました。具体的には、次の作業を行いました。

- リポジトリ instructions とパス スコープの instruction filesがエージェントにどのように伝わるかを確認した。
- instruction file を更新してコーディング標準に従わせた。
- instruction filesがコードに与える影響を確認した。

次は、lint とテストを一貫して実行するために、[再利用可能な quality-checks skill をカスタマイズして実行][next-lesson]します。

## リソース

- [Copilot CLI 用カスタム instruction を追加する][instruction-files]
- [カスタム instruction のサポート][custom-instructions-support]
- [カスタム instruction を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot - instruction filesなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
