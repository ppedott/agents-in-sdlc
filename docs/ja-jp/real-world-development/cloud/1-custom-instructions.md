---
title: "演習 1 - カスタム命令（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときには、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合、または Copilot が知っておくべき背景情報がある場合は、そのコンテキストに Copilot がアクセスできるようにする必要があります。[instruction files][instruction-files]は、そのガイダンスを提供するための仕組みで、Copilot が「何を実行するか」だけでなく「どのように実行するか」も理解できるようにします。

この演習では、次の作業を行います。

- リポジトリのカスタム命令とパス スコープの instruction files を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどのように伝わるかを確認する
- `.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加する

> [!NOTE]
> VS Code ハーネスと CLI ハーネスとは異なり、この演習ではプロンプトの実行前後を比較しません。Copilot cloud agent は GitHub issue 上で非同期に動作するため、リアルタイムで並べて影響を示すことが難しいためです。このハーネスの後半で pull request をレビューするときに、instruction files が与える影響を確認できます。

## Instruction files

### シナリオ

優れた開発チームには、開発手順に関するガイドラインと要件があります。Tailspin Toys では、次の方針を定めています。

- データ層では常に単体テストを使用する必要があります。
- UI はダーク モードを基準とし、モダンな見た目にする必要があります。
- TSDoc ドキュメント コメントをコードのドキュメントとして追加する必要があります。
- 各ファイルの先頭には、そのファイルの役割を説明するコメント ブロックを追加する必要があります。

instruction files を使用して、Copilot が示された手順に沿って作業を行えるよう、必要な情報を提供します。

### カスタム命令

カスタム命令を使うと、Copilot にコンテキストと好みを提供できるため、コーディング スタイルや要件を理解しやすくなります。この強力な機能は、より適切な提案やコード スニペットの生成にも役立ちます。コーディング規約、ライブラリ、好むコメントの種類などを指定できます。リポジトリ全体または特定のタスクに対して、対象となるファイル種別ごとに instructions を作成できます。

instructions ファイルには次の 2 種類があります。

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
5. このプロジェクトの単体テスト作成に固有の instructions を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` や既存ファイルなど、他の instruction files へのリンクを確認してください。これにより、大規模な instruction セットを再利用可能な小さなセットに分割し、参照例へのリンクを追加できます。リンク先のパスは instruction file を基準としている点に注意してください。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内ドキュメントを要求するルールはまだありません。そのため、生成された helper にドキュメント コメントが含まれていませんでした。次の手順で、TSDoc ドキュメント コメントとファイル コメントヘッダーを追加します。

## 新しいリポジトリ標準を追加する

次に、この演習で実際に行う編集を行います。ドキュメントを TSDoc ドキュメント コメントとファイル レベルのコメントヘッダーとしてコード内に配置する、リポジトリ全体のルールを追加します。cloud agent は、このハーネスの後半で割り当てる issue を処理するときに、このルールを読み込みます。

編集前に作業ブランチを作成します（cloud agent は issue の対象ブランチから instruction files を読み取ります。編集内容をクリーンに commit しておく必要があります）。

1. codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前述のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を提供するために設計されています。リポジトリのコーディング標準を文書化して、コード提案を改善しましょう。

1. `.github/copilot-instructions.md` を再度開きます。
2. **Code formatting requirements** セクションを探します。通常は 27 行付近にあります。プロジェクトのコーディング標準を記載していることを確認します。ただし、コード内ドキュメントに関するルールがないため、生成された helper にドキュメント コメントが含まれませんでした。
3. 既存の標準の直下に、ファイル コメントヘッダーと TSDoc ドキュメント コメントを Copilot に追加させる次の Markdown 行を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ レベルの instruction files は全体のガイダンスを提供する `.github/copilot-instructions.md` に配置できます。特定の言語、ファイル種別、タスク向けの instruction は `*.instructions.md` ファイルに配置できます。このリポジトリ全体に適用するドキュメント コメントルールには、リポジトリ レベルのファイルが適しています。

## instruction の更新を commit、push、merge する

cloud agent は、issue が対象としているブランチから instruction files を読み取ります。次の演習で issue を Copilot に割り当てるとき、Copilot は `main` を基点にブランチを作成します。そのため、instruction の変更を `main` に反映しておく必要があります。

1. ファイルをステージして commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` への pull request を作成して merge します。その後、次の演習で割り当てる issue を処理するときに、cloud agent はこれらの instruction を読み取ります。

> [!TIP]
> このワークショップでは `main` に直接作業したい場合は、ブランチを作成せずに変更を直接 `main` に commit できます。ブランチの手順は、実際のプロジェクトで行う一般的な作業をワークショップに反映するためのものです。

## まとめと次のステップ

このプロジェクトの instruction files から Copilot がコンテキストを取得する仕組みを確認し、`.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加しました。このハーネスの残りの演習で作成される pull request で、この標準が適用される様子を確認できます。

次に、[Copilot cloud agent に最初の issue を割り当てます][next-lesson]。

## リソース

- [GitHub Copilot カスタマイズ用の instruction files][instruction-files]
- [カスタム命令を作成するためのベスト プラクティス][instructions-best-practices]
- [カスタム命令を改善するための 5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot - instruction files、custom agentsなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
