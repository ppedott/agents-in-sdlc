---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の演習を始める前に、環境を準備する必要があります。Tailspin Toys リポジトリのコピーを作成し、作業用の[codespace][codespaces]を起動して、エディターで GitHub Copilot Chat が利用できることを確認します。

## ラボ リポジトリのセットアップ

作成するコード用リポジトリのコピーを作成するには、[テンプレート][template-repository]からインスタンスを作成します。新しいインスタンスにはラボに必要なファイルがすべて含まれ、演習を進める間、そのリポジトリを使用します。

1. 新しいブラウザー ウィンドウで、[Tailspin Toys テンプレート][tailspin-template]に移動します。
2. ラボ リポジトリ ページで **Use this template** ボタンを選択し、リポジトリのコピーを作成します。その後、**Create a new repository** を選択します。

    ![テンプレートを使用するボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントの一環としてワークショップを実施する場合は、メンターが示す手順に従ってください。それ以外の場合は、GitHub Copilot にアクセスできる organization 内に新しいリポジトリを作成できます。

    ![リポジトリ テンプレートの設定を入力する画面](../../../_images/ex0-repository-settings.png)

4. 後で参照するため、作成したリポジトリ パス（**organization-or-user-name/repository-name**）をメモします。

> [!NOTE]
> **バックログの準備は完了しています**
>
> テンプレートからリポジトリを作成すると、GitHub issue のバックログが自動的に作成されます。ワークショップ全体でこれらの issue を使用します。自分で issue を作成する必要はありません。

## Codespace の作成

次に、codespace を使ってラボ演習を完了します。

[GitHub Codespaces][codespaces]は、ブラウザー上でコードの作成、実行、デバッグを行えるクラウド型開発環境です。複数のプログラミング言語、拡張機能、ツールをサポートする完全な機能を備えた統合開発環境を提供します。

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

## GitHub Copilot Chat と agent mode を使用する

GitHub Copilot Chat の agent mode にアクセスするには、IDE に GitHub Copilot Chat 拡張機能がインストールされている必要があります。GitHub Codespace を使用している場合は、通常はすでにインストールされています。

> [!TIP]
> GitHub Copilot Chat 拡張機能がインストールされていない場合は、[Visual Studio Code Marketplaceからインストール][copilot-chat-extension]できます。または Visual Studio Code の拡張機能ビューを開き、**GitHub Copilot Chat** を検索して **Install** を選択します。

拡張機能をインストールしたら、GitHub アカウントで認証して Copilot を有効にする必要があります。

1. codespace に戻ります。
2. エディターの右側に Copilot Chat が表示されていない場合は、codespace 上部の **Copilot Chat** アイコンを選択します。
3. Copilot Chat ウィンドウで `Hello world` のようなメッセージを入力し、Enterキーを押します。Copilot Chat が起動します。
4. 認証していない場合は、GitHub アカウントへのサインインを求められます。指示に従って認証します。

    ![Copilot Chat の認証プロンプトの例](../../../_images/ex1-copilot-authentication.png)

5. 認証後、Copilot Chat ウィンドウが表示されます。

## まとめ

ラボ リポジトリのコピーを作成しました。コードの作成を開始するときに使用する codespace の作成も開始しています。

## 次のステップ

Copilot を活用します。[演習 1 - カスタム指示][next-lesson]へ進み、プロジェクトの規約を Copilot に教えます。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces を使ってみる][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
