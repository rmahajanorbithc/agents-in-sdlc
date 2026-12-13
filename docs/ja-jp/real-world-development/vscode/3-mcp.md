---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードでフィルター機能を構築しました。プルリクエストを作成する前に、ブラウザーで実際に動作することを確認する必要があります。アプリを自分でクリックして確認する代わりに、**Playwright MCP サーバー**を接続して、Copilot に実際のブラウザーを操作させ、機能をテストしてもらいます。その後、ブランチを公開してプルリクエストを作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) とは何か、MCP サーバーが新しいツールで Copilot をどのように拡張するかを学ぶ。
- Playwright MCP サーバーをワークスペースに追加する。
- Copilot に、ブラウザーでフィルター機能を手動でテストするよう依頼する。
- ブランチを公開し、フィルター作業のプルリクエストを作成する。

## Model Context Protocol (MCP) とは

エージェントモードは、エディターの外にも手を伸ばせるようになると、はるかに強力になります。Model Context Protocol (MCP) は、Copilot がそれを実現する仕組みです。エージェントが外部のツールやサービスと通信するための標準的な方法です。

![エージェントモードの内部の仕組みと、コンテキスト、LLM、ツール (MCP サーバーや VS Code 拡張機能が提供するツールを含む) とのやり取りを示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部のツールやサービスと通信するための方法を提供します。MCP を使うと、AI エージェントは外部のツールやサービスとリアルタイムで通信できます。これにより、(リソースを使って) 最新の情報にアクセスし、(ツールを使って) ユーザーの代わりに操作を実行できます。

これらのツールとリソースには、MCP サーバーを通じてアクセスします。MCP サーバーは、AI エージェントと外部のツールやサービスの間の橋渡しをします。MCP サーバーは、AI エージェントと外部ツール (既存の API や、NPM パッケージなどのローカルツール) の間の通信を管理します。各 MCP サーバーは、AI エージェントがアクセスできる異なるツールとリソースのセットを表します。

広く使われている既存の MCP サーバーには、次のようなものがあります。

- **[GitHub MCP サーバー](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理するための一連の API へのアクセスを提供します。AI エージェントは、新しいリポジトリの作成、既存のリポジトリの更新、Issue やプルリクエストの管理などの操作を実行できます。
- **[Playwright MCP サーバー](https://github.com/microsoft/playwright-mcp)**: Playwright を使ったブラウザー自動化機能を提供します。AI エージェントは、Web ページへの移動、フォームへの入力、ボタンのクリックなどの操作を実行できます。

ほかにも、さまざまなツールとリソースへのアクセスを提供する MCP サーバーが数多くあります。GitHub は、エコシステムの発見しやすさと貢献を促進するために、[MCP レジストリ](https://github.com/mcp)をホストしています。

> [!CAUTION]
> セキュリティについては、MCP サーバーをプロジェクト内のほかの依存関係と同様に扱ってください。MCP サーバーを使う前に、ソースコードを注意深く確認し、公開元を検証し、セキュリティ上の影響を検討してください。信頼できる MCP サーバーのみを使用し、機密性の高いリソースや操作へのアクセスを許可する際は注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` ファイルは、この VS Code ワークスペースで利用できる MCP サーバーを構成します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. すでに `github` サーバーが構成されているはずです。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` のエントリはプロジェクトテンプレートに含まれており、前の演習で Copilot が Issue のバックログを読み取れたのはそのためです。これは[リモートの GitHub MCP サーバー][remote-github-mcp-server]を使用するため、ローカルにインストールするものはありません。VS Code が HTTP で接続し、Copilot がそのツールを初めて使うときに GitHub で認証します。

## Playwright MCP サーバーを追加する

次に、2 つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]は、Copilot が操作できるブラウザーを提供します。機能をテストするのに必要なものです。

1. `.vscode/mcp.json` で、`github` と並べて `playwright` のエントリを追加し、ファイルを次のようにします。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` サーバーとは異なり、`playwright` は**ローカル**サーバーです。VS Code は、`npx @playwright/mcp@latest` を実行して、ユーザーのマシン上で起動します。`--headless` フラグは、ウィンドウを表示せずにブラウザーを実行するよう Playwright に指示します。表示するデスクトップがない Codespace 内では必須です。

> [!NOTE]
> Tailspin Toys プロジェクトでは、すでにエンドツーエンドテストに Playwright を使用しているため、Playwright に必要なブラウザーは通常すでにインストールされています。後で Copilot からブラウザーがないと報告された場合は、`npx playwright install chromium` を実行するよう依頼して、もう一度試してください。

## サーバーを起動して信頼する

VS Code は MCP サーバーを**オンデマンド**で起動します。Copilot がサーバーのツールを初めて必要としたときに、VS Code がそのサーバーを起動し、信頼するかどうかの確認を求めます。

1. `.vscode/mcp.json` の `playwright` エントリの上に、**Start** アクションが表示されます。選択すると、サーバーを今すぐ起動し、構成が正しいことを確認できます。
2. サーバーを信頼するかどうかの確認が VS Code から求められたら、構成を確認し、サーバーを起動できるように信頼することを選択します。

手動での起動は省略可能です。省略した場合は、次の手順で Copilot が初めてそのツールを必要としたときに、VS Code がサーバーを起動し (信頼するかどうかを確認します)。

## フィルター機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]は、Copilot が操作できる本物のブラウザーを提供します。アプリを自分でクリックして作業を確認する代わりに、エージェントがページを開き、移動し、フィルターを適用し、結果を読み取って報告し、見たものを要約します。会話から離れることなく、機能が期待どおりに動作することを確認できる最速の方法です。

内部的には、Playwright MCP サーバーは、スクリーンショットではなくページの[アクセシビリティツリー][playwright-mcp-server]を基に動作します。つまり、エージェントは、支援技術と同じように、構造化されたラベル付きの要素 (ボタン、リンク、リスト項目) を基に推論します。そのため、簡単な機能チェックが、簡易なアクセシビリティの確認も兼ねます。

サーバーが接続され、アプリが実行されている状態で、構築したフィルター機能を実際に操作するよう Copilot に依頼します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は、Playwright MCP サーバーを通じてブラウザーを起動し、各手順を実行して、見つけたことを報告します。その要約を Issue の受け入れ基準と照らして読んでください。おかしな点があれば、フォローアップの質問をするか、プルリクエストを作成する前にコードの修正を依頼します。

> [!NOTE]
> このテストでは、アプリが `http://localhost:4321` で実行されている必要があります。開発サーバーを停止した場合は、プロンプトを送信する前に再起動してください。Copilot が Playwright MCP サーバーを初めて使うときに、ブラウザーのダウンロードが必要になる場合があります。ブラウザーがないと報告された場合は、`npx playwright install chromium` を実行するよう依頼して、もう一度試してください。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認できたので、チームがレビューできるように、プルリクエスト (PR) を作成する準備が整いました。最初の手順は、`filtering-vscode` ブランチを公開することです。

1. Codespace の **Source Control** パネルに移動し、Copilot が行った変更を確認します。
2. **+** アイコンを選択して、変更をステージします。
3. **Sparkle** ボタンを使って、コミットメッセージを生成します。

   ![行われた変更を示す Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択して、ブランチをリポジトリにプッシュします。

## プルリクエストを作成する

プルリクエストの作成方法は、github.com や GitHub コマンドラインインターフェイス (CLI) など、いくつかあります。ただし、すでに GitHub Copilot を使っているので、PR の作成も任せてしまいましょう。Copilot は、関連する Issue を見つけ、それに関連付けた PR を作成できます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して、新しいセッションを開始します。
2. エージェントのドロップダウンで **Agent** が選択されていることを確認し、Copilot が GitHub ツールを使えるようにします。
3. PR を作成するよう Copilot に依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて、**Continue** を選択して、情報の収集と操作の実行に必要なタスクを Copilot に許可します。GitHub ツールを初めて使うときに、GitHub での認証を求められる場合があります。表示される手順に従って許可してください。
5. Copilot が Issue を検索し、適切なものを見つけて、PR を作成する様子を確認します。
6. Copilot が生成したリンクを選択してプルリクエストを確認しますが、**まだマージしないでください**。

## まとめと次のステップ

おめでとうございます。この演習では、次のことを行いました。

- Model Context Protocol (MCP) とは何か、MCP サーバーが新しいツールで Copilot をどのように拡張するかを学んだ。
- Playwright MCP サーバーをワークスペースに追加した。
- リリースする前に、ブラウザーでフィルター機能を手動でテストするために使用した。
- ブランチを公開し、フィルター作業のプルリクエストを作成した。

MCP サーバーを機能の*テスト*に使いましたが、MCP は Copilot を拡張する方法の 1 つにすぎません。次は、[カスタムエージェントを作成][next-lesson]して、アクセシビリティレビューのような特定のタスクを効率化しましょう。

## リソース

- [What the heck is MCP and why is everyone talking about it?][mcp-blog-post]
- [Microsoft Playwright MCP サーバー][playwright-mcp-server]
- [GitHub MCP サーバー][github-mcp-server]
- [GitHub MCP レジストリ][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
