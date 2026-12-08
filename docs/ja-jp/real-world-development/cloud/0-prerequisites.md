---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agent の演習を始める前に、環境を準備する必要があります。Tailspin Toys リポジトリのコピーを作成し、instruction files を編集して cloud agent の作業を確認するための[codespace][codespaces]を起動します。

## ラボ リポジトリのセットアップ

作成するコード用リポジトリのコピーを作成するには、[テンプレート][template-repository]からインスタンスを作成します。新しいインスタンスにはラボに必要なファイルがすべて含まれます。演習を進める間、そのリポジトリを使用します。

1. 新しいブラウザー ウィンドウで、[Tailspin Toys テンプレート][tailspin-template]に移動します。
2. ラボ リポジトリ ページで **Use this template** ボタンを選択し、リポジトリのコピーを作成します。その後、**Create a new repository** を選択します。

    ![テンプレートを使用するボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントの一環としてワークショップを実施する場合は、メンターが示す手順に従ってください。それ以外の場合は、GitHub Copilot にアクセスできる organization 内に新しいリポジトリを作成できます。

    ![リポジトリ テンプレートの設定を入力する画面](../../../_images/ex0-repository-settings.png)

4. 後で参照するため、作成したリポジトリ パス（**organization-or-user-name/repository-name**）をメモします。

## Codespace の作成

次に、codespace を使ってラボ演習を完了します。

[GitHub Codespaces][codespaces]はブラウザー上でコードの作成、実行、デバッグを行えるクラウド型開発環境です。複数のプログラミング言語、拡張機能、ツールをサポートする完全な機能を備えた統合開発環境を提供します。

1. 新しく作成したリポジトリに移動します。
2. 緑色の **Code** ボタンを選択します。

    ![Code ボタンを選択する画面](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、**+** ボタンを選択して新しい Codespace を作成します。

    ![新しい codespace を作成する画面](../../../_images/ex0-create-codespace.png)

codespace の作成には数分かかります。ただし、必要なサービスを手動でインストールする場合よりもかなり速いです。その間、次に取り上げる GitHub Copilot の他の機能を確認できます。

> [!CAUTION]
> 後の演習で codespace に戻ります。今はブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは codespace またはローカルの[dev container][dev-containers]内で実行するように構成されています。どちらもスムーズに進められるよう、必要な前提ツールが環境にインストールされています。ローカルで実行する場合は、クローンしたリポジトリを VS Code で開き、プロンプトが表示されたら **Reopen in Container** を選択してください。VS Code は、codespace が使用するものと同じ dev container を構築します。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## まとめ

ラボ リポジトリのコピーを作成しました。Copilot cloud agent と連携して作業するための codespace の作成も開始しています。

## 次のステップ

cloud agent が従うカスタム命令を追加します。[演習 1 - カスタム命令][next-lesson]へ進んでください。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces を使ってみる][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
