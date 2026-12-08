---
slug: ja-jp/real-world-development/cli
title: "GitHub Copilot CLI"
description: "2つの Tailspin Toys の変更を構築、検証、提供しながら、Copilot CLI のモード、カスタマイズ、MCP tool、pull request の自動化を学習します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** は、ターミナルで GitHub Copilot をエージェント型コーディング アシスタントとして利用できます。コードベースを調査し、コードを生成し、コマンドを実行し、外部ツールに接続できます。コマンド ラインですべての作業を完結できるため、グラフィカル エディターに切り替えることなく作業の流れを維持できます。

ワークショップでは、1つの継続的な Tailspin Toys ワークフローに沿って進めます。

1. GitHub Codespacesでプロジェクトを準備し、Copilot CLI をインストールして操作に慣れる。
2. 対象を絞った星評価の変更を行い、ブラウザーで確認して、最初の pull request (PR) を手動で mergeする。
3. フィルター issueから開始し、Plan モードでアプローチを定義し、Autopilot モードで構築し、Interactive モードでレビューする。
4. リポジトリ instructions を更新し、フィルター作業に適用する。
5. 既存の `quality-checks` skill をカスタマイズし、プロジェクト チェックの実行に使用する。
6. Playwright Model Context Protocol（MCP）サーバーを追加し、ブラウザーでフィルターを確認する。
7. 品質保証（QA）custom agent を作成し、要件、カバレッジ、検証証拠のレビューに使用する。
8. フィルターの完全な変更をレビューし、フィルター PR に Agent Merge を使用する。
9. コンテキスト、モデル、共有、省略可能な cloud delegation向けの便利なスラッシュ コマンドを確認する。

ワークショップに集中するため、星評価用とフィルター用の 2つの PRを作成します。フィルター用には instruction の更新、skill の更新、QA プロファイル、テストを含めます。フィルターと品質ワークフローは、各ツールの確認中に作業を積み重ねられるよう、1つの会話とブランチを共有します。

## レッスン

| レッスン | トピック | 説明 |
| ------ | ----- | ----------- |
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成する |
| [1. Copilot CLI のインストール][ex1] | インストール | Copilot CLI をインストールして認証し、操作に慣れる |
| [2. 星評価を追加する: クイック ウィン][ex2] | 最初の変更 | 既存の評価と null フォールバックを表示し、最初の PR を mergeする |
| [3. エージェント モード: Plan と Autopilot][ex3] | エージェント モード | issue から機能を計画し、Autopilotで構築し、Interactive モードでレビューする |
| [4. カスタム instruction で Copilot をガイドする][ex4] | コンテキスト | instruction を確認して更新し、フィルターに適用する |
| [5. quality-checks skill をカスタマイズして使用する][ex5] | 再利用可能なチェック | 既存の skill を確認し、レポート形式を変更して実行する |
| [6. Playwright MCP を使って機能を検証する][ex6] | ブラウザーでの確認 | CLI に MCP を設定し、フィルター動作を確認する |
| [7. QA エージェントを作成して使用する][ex7] | 要件とカバレッジ | 専門プロファイルを作成して選択し、最終的な検証証拠を収集する |
| [8. 機能 PR を作成して mergeする][ex8] | レビューと merge | 完全な変更をレビューし、PR を作成して Agent Merge を使用する |
| [9. GitHub Copilot CLI のスラッシュ コマンド][ex9] | CLI 機能 | コンテキスト、モデル、共有、cloud agentへの省略可能な委任を確認する |
| [10. まとめと次のステップ][ex10] | まとめ | ワークフロー、再利用可能なカスタマイズ、追加リソースを確認する |
| [省略可能: Foundry を組み込む][foundry] | ホスト型エージェント | モデルを準備し、カタログに基づいたエージェントをデプロイし、Web サイトに接続する |

## 前提条件

このワークショップに参加する前に、次を準備してください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかの有効なプランがある GitHub アカウント
- [ ] リポジトリと Codespace を作成する権限
- [ ] ターミナル / コマンド ライン操作の基本的な知識

> [!TIP]
> 有料プランがありませんか。認証済みの学生は [GitHub Education][student-plan] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用する agent、MCP、code review、Copilot CLI の機能が含まれています。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合は、管理者が Copilot CLI を使用可能に設定していることを確認してください。

## はじめる

**[前提条件から始める →][ex0]**

[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[student-plan]: https://github.com/education/students
[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
