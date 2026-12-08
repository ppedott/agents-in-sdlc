---
title: "演習 1 - カスタム指示（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときには、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合、または Copilot が知っておくべき背景情報がある場合は、そのコンテキストに Copilot がアクセスできるようにする必要があります。Copilot と特定のコンテキストを共有する方法はいくつかあります。中でも重要なのが[instruction files][instruction-files]で、コード生成に関するガイダンスを提供する仕組みです。

この演習では、次の作業を行います。

- リポジトリのカスタム命令とパス スコープの instruction files を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどのように伝わるかを確認する
- 現在の instruction を使ってフィルター用の最初のデータ セグメント（publishers helper）を生成する
- `.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加する
- 同じプロンプトを再実行し、生成されたコードが新しい標準を取り入れる様子を確認する
- instruction の更新とフィルター セグメントを `main` に commit し、次の演習で Copilot が更新されたガイダンスを使用できるようにする

> [!CAUTION]
> 生成されたコードは、設定した標準と一致しない場合があります。Copilot は非決定的です。この演習の目的は、instruction を更新した後に動作の傾向が変わることを確認することであり、出力を文字どおり一致させることではありません。

## Instruction files

### シナリオ

優れた開発チームには、開発手順に関するガイドラインと要件があります。Tailspin Toys では、次の方針を定めています。

- データ層では常に単体テストを使用する必要があります。
- UI はダーク モードを基準とし、モダンな見た目にする必要があります。
- TSDoc ドキュメント コメントをコードのドキュメントとして追加する必要があります。
- 各ファイルの先頭には、そのファイルの役割を説明するコメント ブロックを追加する必要があります。

instruction files を使用して、Copilot が示された手順に沿って作業を行えるよう、必要な情報を提供します。

### カスタム指示

カスタム指示を使うと、Copilot にコンテキストと好みを提供できるため、コーディング スタイルや要件を理解しやすくなります。この強力な機能は、より適切な提案やコード スニペットの生成にも役立ちます。コーディング規約、ライブラリ、好むコメントの種類などを指定できます。リポジトリ全体または特定のタスクに対して、対象となるファイル種別ごとに instructions を作成できます。

instruction filesには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送られる単一の instruction file です。このファイルには、プロジェクト レベルの情報を記載します。ほとんどの chat または CLI リクエストに関係するコンテキスト、使用するテクノロジー スタック、構築中のものの概要、ベスト プラクティス、全般的なガイダンスなどを含めることができます。
- `.github/instructions/*.instructions.md` ファイルは、特定のタスクまたはファイル種別に対して作成できます。TypeScript や Astro などの特定の言語、UI コンポーネントの作成、新しい単体テスト セットの作成などに関するガイドラインを指定できます。

> [!NOTE]
> IDE で作業している場合、instruction files は Copilot Chat のコード生成にのみ使用されます。コード補完や次の編集候補には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コードを生成するときにリポジトリ レベルと `*.instructions.md` ファイルの両方を使用します。後者には `applyTo` frontmatter が含まれます。
>
> Copilot は、AGENTS.md や CLAUDE.md を含む[他の標準による instruction files もサポート][custom-instructions-support]しています。

### instruction files の管理に関するベスト プラクティス

instruction files の作成について詳しく説明することは、このワークショップの範囲を超えています。ただし、サンプル プロジェクトにある例は代表的な方法を示しています。概要は次のとおりです。

- `copilot-instructions.md` の instruction は、構築中のものの説明、プロジェクトの構造、全般的なコーディング標準など、プロジェクト レベルのガイダンスに絞ります。
- `*.instructions.md` ファイルは、単体テスト、Astro コンポーネント、データ層、特定のタスクなど、ファイル種別やタスク固有の instruction を提供するために使用します。
- 自然言語を使用します。ガイダンスを明確にし、推奨するコードの例と避けるべきコードの例を示します。

AI の使い方と同様に、instruction files の正解は 1つではありません。試行錯誤を通じて、最適な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使用するすべてのプロジェクトには、充実した instruction files のセットを用意することを推奨します。このプロジェクトの内容を確認すると、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、多数のタスク向けの instruction があることがわかります。
>
> Copilot は instruction files の生成も支援できます。各サーフェスで操作方法は異なります。たとえば VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` を使用します。該当する場合は、使用中のサーフェスに対応するレッスンで説明します。
>
> テンプレートや出発点を探していますか。[awesome-copilot][awesome-copilot]では、instruction files、custom agents、その他のリソースを確認できます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトの instruction files を確認する

このリポジトリに含まれる instruction files を確認します。コアとなる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明に加えて、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の **GitHub Actions Workflows** に関する入れ子のガイダンスにも注目してください。これらは Copilot を使用するすべての操作に適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データ層、テストなどの instruction があることを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドを確認してください。このフィールドは、instruction を適用する glob をリポジトリのルートを基準に設定します。この場合、TypeScript のテストファイル（たとえば `**/*.test.ts` に一致するファイル）が対象になります。
5. このプロジェクトの単体テスト作成に固有の instruction を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` や既存ファイルなど、他の instruction files へのリンクを確認してください。これにより、大規模な instruction セットを再利用可能な小さなセットに分割し、参照例へのリンクを追加できます。リンク先のパスは instruction file を基準としている点に注意してください。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内ドキュメントを要求するルールはまだありません。次の手順で、TSDoc ドキュメント コメントとファイル コメントヘッダーを追加します。

## 作業用ブランチを作成する

ここではベスト プラクティスに従い、作業用ブランチを作成します。

1. 前の演習の codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## instruction を更新する*前*に Copilot Chat を使用する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、クリーンな会話を開始します。モードとモデルの選択は演習ごとに異なります。重要な箇所で指定します。

カスタム instruction が与える影響を確認するため、現在の instruction file を使ってプロンプトを送信します。後で instruction を更新し、同じプロンプトを再送して違いを確認します。

1. 前の演習で開いたエディター タブを閉じ、Copilot が必要なコンテキストだけを取得できるようにします。
2. `src/lib/publishers.ts` を開き、helper を配置する場所を Copilot に伝えます。
3. Chat ビューの agents dropdown から **Agent** を選択し、Copilot にファイル変更を適用させます。

   ![Chat ビューの agent ピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調査し、helper ファイルとテストにまたがるコード更新を適用する場合があります。
6. 提案された helper は、最初の引き数として `db` クライアントを受け取り、publisher オブジェクトの型付き配列を返す型付き関数です。これは、`src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ層規約によるものです。
7. 提案されたコードに、TSDoc ドキュメント コメントとファイル レベルのコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくてもドキュメント コメントを追加する場合があります。その場合でも問題ありません。instruction の更新後に標準が一貫して適用されるかを確認することが目的です。

## 新しいリポジトリ標準を追加する

前述のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を提供するために設計されています。リポジトリのコーディング標準を文書化して、コード提案を改善しましょう。

1. `.github/copilot-instructions.md` を再度開きます。
2. 通常は 27 行付近にある **Code formatting requirements** セクションを探します。プロジェクトのコーディング標準を記載していることを確認します。ただし、コード内ドキュメントに関するルールがないため、生成された helper にドキュメント コメントが含まれませんでした。
3. 既存の標準の直下に、ファイル コメントヘッダーと TSDoc ドキュメント コメントを Copilot に追加させる次の Markdown 行を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ レベルの instruction files は全体のガイダンスを提供する `.github/copilot-instructions.md` に配置できます。特定の言語、ファイル種別、タスク向けの instruction は `*.instructions.md` ファイルに配置できます。このリポジトリ全体に適用するドキュメント コメントルールには、リポジトリ レベルのファイルが適しています。

## プロンプトを再実行して変更を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話をクリアします。
2. `src/lib/publishers.ts` を再度開き、Copilot が正しいファイルに注目できるようにします。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメント ブロックが追加されていることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数にも、次のような TSDoc コメントが含まれていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

これで、Copilot に新しいプロジェクト標準を適用させ、次の演習で使用する実際のコードに反映させることができました。

## instruction を commit してブランチを pushする

instruction files はリポジトリのほかのファイルと同じように管理します。ブランチを commit して pushしましょう。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナル ウィンドウを開きます。
2. ターミナルで、instruction の更新と helper の変更が存在することを確認するため、次を実行します。

   ```bash
   git status
   ```

3. ターミナルで、instruction の更新と Copilot が helper 基盤用に変更したファイルをステージして commit します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの追加のサポート更新が表示された場合は、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチを pushします。

   ```bash
   git push -u origin custom-instructions
   ```

## pull request を作成して mergeする

ブランチを pushしたので、ドキュメント標準の issue をバックログから紐付けます。手動でも作成できますが、プロジェクトに接続済みの GitHub ツールを使用して Copilot に作成を依頼できます。Copilot に issue を見つけさせ、issue を close する PR を作成し、mergeさせましょう。

> [!NOTE]
> これは Copilot に GitHub 上の操作を実行させる最初の演習です。プロジェクト テンプレートは GitHub ツールをワークスペースに接続済みなので、セットアップは不要です。初めてツールを使用するときに VS Code が GitHub へのサインインを求める場合があります。指示に従ってアクセスを許可してください。この接続がどのように機能するかは、Model Context Protocol に関する後の演習で学習します。

1. codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、agent picker で **Agent** を選択します。
3. Copilot に、instruction files の更新に関する issue を検索し、現在のブランチから PR を作成するよう依頼します。PR には instruction の更新と、新しい publishers helper 基盤の説明を含めます。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot は issue の検索と PR の作成を開始します。
5. GitHub 操作を Copilot が実行できるよう求められたら、コマンドを確認して適切な場合に **Allow** を選択します。
6. PR が作成されたら、次のプロンプトを使って PR を mergeし、ブランチを main に戻します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作とシェル コマンドの実行を Copilot に許可するよう求められたら、適切な場合に **Allow** を選択します。

GitHub Copilot の支援を受けて pull request を作成し、mergeできました。

## まとめと次のステップ

このプロジェクトの instruction files から Copilot がコンテキストを取得する仕組みを確認し、VS Code の Copilot Chat を使って次の作業を行いました。

- *現在の* instruction を使ってコード生成プロンプトを送信し、Copilot の出力を確認した
- `.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加した
- 同じプロンプトを再実行し、提案されたコードが新しい標準を取り入れる様子を確認した
- instruction の更新と helper 基盤を `main` に commit し、次の演習の基礎を用意した

次は、[Agent mode][next-lesson]でこれらの instruction を活用し、Copilot にコードベース全体の新機能を追加してもらいます。

## リソース

- [GitHub Copilot カスタマイズ用の instruction files][instruction-files]
- [カスタム instruction の作成に関するベスト プラクティス][instructions-best-practices]
- [カスタム instruction を改善するための 5つのヒント][copilot-instructions-five-tips]
- [個人用カスタム instruction][personal-instructions]
- [Awesome Copilot - instruction files、custom agentsなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
