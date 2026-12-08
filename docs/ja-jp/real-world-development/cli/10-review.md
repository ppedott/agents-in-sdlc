---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI ワークフロー、2つの pull request、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

継続的な Tailspin Toys ワークフロー全体で GitHub Copilot CLI を使用しました。次の作業を行いました。

- Codespace を準備し、Copilot CLI をインストールし、プロジェクトを確認して、シード済みのフィルター issue を見つけた。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初の pull request (PR) を手動で mergeした。
- フィルター issueから開始し、Plan モードでアプローチを定義し、Autopilot モードで構築し、Interactive モードでレビューした。
- カスタム instructionでエージェントをガイドし、既存の `quality-checks` skill をカスタマイズして単体テスト、lint、型チェックを実行した。
- Playwright Model Context Protocol（MCP）サーバーを追加し、実際のブラウザーでフィルターを確認した。
- 品質保証（QA）カスタムエージェントを作成して選択し、要件、カバレッジ、skill の結果、ブラウザー証拠を評価した。
- フィルターの完全な変更を確認し、フィルター PR に対して Agent Merge を承認した。
- コンテキスト、モデル、共有、省略可能な cloud delegation用のスラッシュ コマンドを確認した。

## 完成した成果

ワークショップには、更新された `main` からそれぞれ独立したブランチで作成される 2つの PR マイルストーンがあります。

1. **星評価:** 既存の `starRating` と、評価なしの明示的な状態をゲームカードに表示する。
2. **フィルターと品質ワークフロー:** フィルターを実装し、instruction を更新して機能に適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルを作成し、関連テストを含める。

フィルターの計画から PR の作成まで、同じ会話とブランチを使用しました。ワークショップを簡略化するため、この作業を 1つの PR にまとめました。

## 検証の種類

コードを複数の方法で確認しました。自動テスト、自分によるブラウザー確認、MCP経由での Copilot のブラウザー確認です。`quality-checks` skill は単体テスト、lint、型チェックを実行し、新しいフォーマットで結果を報告しました。QA は PR 前に、要件とテスト カバレッジのレビューと合わせてこれらの結果を統合しました。

追加するテストは実際の不足を埋める必要があります。新しいテストを必要としない QA 実行でも正しい場合があります。mergeを承認する前にコードと証拠をレビューし、変更後には影響を受ける証拠を更新してください。

## ベスト プラクティス

Copilot に与えるコンテキストとツールが作業を形づくります。このワークショップでは、instruction を更新し、skill をカスタマイズし、QA プロファイルを作成し、MCP サーバーを設定しました。これらのカスタマイズを会話間で再利用し、チームのニーズの変化に合わせて調整してください。instruction は標準を設定し、skill は反復可能なタスクを説明し、カスタムエージェントは専門的な役割を定義し、MCP サーバーは外部ツールを接続します。エージェントの概要だけでなく、実際の変更と tool の結果を確認してください。

タスクに合わせて**モードとモデル**を選択します。構築前にアプローチを検討するには **Plan**、対象を絞った変更で作業状況を把握し続けるには **Interactive**、スコープが明確なタスクには **Autopilot** を使用します。日常的な編集には高速なモデル、複雑な作業には高性能なモデルを選択します。

インフラストラクチャだけでなく、コンテキストも重要です。構築するもの、理由、方法を明確に説明すると、出力が大きく変わります。

## さらに確認する内容

コア ワークフローは完了しました。ほかにも確認する価値がある CLI 機能があります。

- `/review` でコードレビュー エージェントに変更を分析させる。
- `/rubber-duck`で問題を整理し、別の視点を得る。
- `/fleet`で独立したサブタスクを並列にオーケストレーションする。
- `/worktree`で別タスクを分離する。
- `/delegate`でタスクを Copilot cloud agent に委任する。

## 次のステップ

どの tool も使い続けることが上達の最良の方法です。本番コード、趣味のコード、長年構想しているもののまだ作り始めていない小さなアプリなどに使用してください。チームと学習内容を共有し、チームの学習内容から学びましょう。そして、いつものようにドキュメントを確認してください。

ターミナルから Tailspin Toys を拡張する場合は、省略可能な[Foundry Backer Conciergeシリーズ][foundry]へ進んでください。ほかの環境と比較する場合は、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI の概要][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLIで pull request を管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
