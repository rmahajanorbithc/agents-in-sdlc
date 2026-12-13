---
title: "演習 2 - Copilot エージェントモードで新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの最も単純な更新でさえ、通常は複数のファイルの更新と、テストの実行などの操作が必要です。開発者としての流れは、必要なファイルをすべて探し出し、変更を加え、テストを実行し、デバッグし、見落としたファイルを突き止め、さらに別の更新を行う、というものです。これが延々と続きます。

ここで活躍するのが Copilot エージェントモードです。

Copilot エージェントモードは、IDE 内でより自律的に動作するように作られています。開発者と同じように、まず既存のプロジェクト構造を探索し、必要な更新を行い、テストなどのタスクを実行し、見つかった間違いを自動的に修正します。エージェントモードを使って、サイトに新機能を導入する方法を見てみましょう。

> [!NOTE]
> 名前は似ていますが、エージェントモードとクラウドエージェントは、異なる 2 種類の体験のために作られています。エージェントモードは IDE 内でタスクを実行するため、素早いフィードバックサイクルとやり取りが可能です。クラウドエージェントはペアプログラマーとして設計されており、チームメンバーのように非同期で動作し、Issue やプルリクエストを通じてやり取りします。

この演習では、次のことを学びます。

- Copilot エージェントモードがプロジェクトを探索し、関連するファイルを特定し、連携した変更を加える方法。
- GitHub Copilot エージェントモードが UI とデータ層にまたがる新機能を実装する方法。
- コードベースにマージする前に、Copilot エージェントモードが生成した変更とテストをレビューする方法。

## シナリオ

ゲームの一覧が増えるにつれて、ユーザーがカテゴリとパブリッシャーで絞り込めるようにしたくなります。前の演習ですでにパブリッシャーのヘルパーを追加しました。ここでは、残りのデータ層、UI、テストの作業を Copilot エージェントモードで仕上げます。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の Web サイトを確認して、現在の機能を把握しましょう。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディングプラットフォームです。ユーザーはゲームを一覧表示し、その詳細を表示できます。Web サイトは単一の Astro アプリで、ビルド時にページを静的 HTML としてレンダリングします。ページは、フロントマターで Drizzle ORM を通じてローカルの SQLite データベースに直接クエリを実行します。別個のバックエンド API やクライアントサイドの UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` にあり、インタラクティブな機能は、標準の DOM API を使った、スコープの限定された小さな Astro の `<script>` で追加します。

### Web サイトを起動する

Web サイトを簡単に実行できるように、単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。GitHub Codespace では、次の手順で実行できます。

1. Codespace に戻ります。前の演習の後で `main` に戻っているはずです。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、Codespace 内で新しいターミナルウィンドウを開きます。
3. このフィルター作業用に、新しいブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して、Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備ができると、次のような URL を示すバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` のブラウザーウィンドウを開くよう求めるダイアログボックスが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルの Astro サーバーのアドレス `http://localhost:4321` を選択して、Web サイトを開きます。

> [!NOTE]
> Codespace を使用している場合、Codespace のターミナルでローカルホストの URL のリンクを選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的にリダイレクトされます。これは Codespace へのプライベートトンネルで、Web サーバーをホストしています。

### Web サイトを確認する

Web サイトが実行されたら、その機能を確認できます。Web サイトの主な機能は次のとおりです。

- **ホームページ**: ボードゲームの一覧を、タイトル、画像、説明とともに表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、そのゲームのタイトル、説明、パブリッシャー、カテゴリなどの詳細情報を表示する詳細ページに移動します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、Codespace に戻り、Copilot Chat パネルを開いて、**New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習ごとに異なります。重要な場合は、各手順で説明します。

Web サイトの初期実装は動作しますが、新しい機能を追加して強化したいと考えています。まずバックログを確認しましょう。テンプレートからプロジェクトを設定したときに、Issue のバックログが自動的に作成されています。GitHub Copilot に、その項目を表示するよう依頼します。

1. Chat ビューのエージェントのドロップダウンから **Agent** を選択します。**Agent** エージェントは、ファイルをまたいだ変更を自律的に計画して実装し、ターミナルコマンドを実行し、ツールを呼び出します。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者は、特定のモデルを推奨しているわけではありません。ワークショップの作成時に Claude Sonnet 4.5 を使用したため、手順に記載しています。受け取るコードの提案が比較的一貫していて、良い体験になることを期待しています。ただし、LLM は確率的に動作するため、受け取る提案がワークショップの記載と異なる場合があります。これは正常であり、想定されたことです。

> [!NOTE]
> LLM は確率的に動作するため、Copilot が別の MCP コマンドを使う場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを Copilot に送信して、Issue のバックログについて尋ねます。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```
4. **Continue** を選択して、すべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

Copilot が、ユーザーにとって最も役立つと考える項目に基づいて、項目の優先順位付けまで行ってくれたことに注目してください。

## 指示ファイルを確認する

エージェントにコードを生成させる前に、Copilot が作業するためのコンテキストを提供する指示ファイルを確認しておきましょう。[ユーザーインターフェイス (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) ファイルを使用します。このファイルには、Web サイトに機能を追加する際の進め方に関するコンテキストが含まれています。

1. Codespace で、`.github/instructions/ui.instructions.md` に移動します。
2. 機能を追加する際の進め方に関する全体的なガイダンスを確認します。これには次の内容が含まれます。
   - アーキテクチャの概要。
   - コンポーネント設計、テスト容易性、アクセシビリティの原則。
   - 次のようなさまざまなファイルの種類向けの、特定の指示ファイルへのリンク。
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 指示ファイルでは、ほかの指示ファイルとプロジェクト内のファイルの両方を参照できます。パスは、指示ファイルの場所からの相対パスです。これにより、再利用、複雑な指示の小さく管理しやすい単位への分割、例やテンプレートの提供が可能になります。

## フィルター機能を実装する

フィルターを完成させるには、アプリケーションに少なくとも 3 つの個別の更新が必要です。

- データ層 (`src/lib/`) に、残りのフィルターロジックを追加または改善する。
- フィルターの動作に対するテストを追加または更新する。
- ゲーム一覧ページを更新して、フィルター UI を導入する。

さらに、すべてをコードベースにマージする前に、テストを実行し、成功させる必要があります。Copilot エージェントモードなら、これらのタスクを任せられます。機能を追加しましょう。

1. Copilot との現在の会話を続けることも、**New Chat** を選択して新しい会話を始めることもできます。
2. **Add Context**、**Instructions** を選択し、指示ファイルとして **ui** を選択します。

   ![UI 指示ファイルを選択する例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェントのドロップダウンで、**Agent** が引き続き選択されていることを確認します。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. モデルとして **Claude Sonnet 4.5** が引き続き選択されていることを確認します。
5. 次のプロンプトを使用して、バックログ内の関連する Issue に基づいて機能を実装するよう Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot が、まずプロジェクトを探索し、目的の機能に関連するファイルを探し始める様子を確認します。データ層のヘルパーと UI、そしてテストの両方を見つけているはずです。その後、ファイルを変更し、テストを実行し始めます。

   ![Copilot がプロジェクトのファイルを探索している様子を示すスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot は、プロジェクトの探索、ファイルの変更、テストの実行など、いくつかのタスクを実行します。タスクとコードベースの複雑さによっては、数分かかる場合があります。その間、コードエディターに **Keep** と **Undo** ボタンが表示されることがあります。Copilot の作業が終了すると、すべての変更に対する **Keep** または **Undo** が表示されるため、作業中に選択する必要はありません。

7. Copilot から求められたら、**Continue** を選択してテストを実行します。

   ![テストの実行に問題がないかを確認するダイアログが Copilot Chat ペインに表示されている様子を示すスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理の途中で、いくつかの一時停止が発生したり、一部のテストが失敗したりすることがあります。問題ありません。Copilot は、タスクが完了してエラーが検出されなくなるまで、コード生成とテストを行き来します。

   ![Copilot エージェントモードの完了したチャットセッションを示すスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに潜在的な問題がないか確認します。

> [!CAUTION]
> Copilot やその他の AI ツールが生成したコードは、常にレビューすることが重要です。

10. Web サイトを実行しているブラウザーに戻り、新しい機能を試します。
11. すべてが動作することを確認し、コードをレビューしたら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

おめでとうございます。この演習では、GitHub Copilot エージェントモードを使って、Tailspin Toys の Web サイトに新しい機能を追加する方法を確認しました。次のことを学びました。

- GitHub Copilot エージェントモードは、UI とデータ層にまたがる新機能を実装できる。
- Copilot エージェントモードは、プロジェクトを探索し、関連するファイルを特定し、連携した変更を加えられる。
- コードベースにマージする前に、Copilot エージェントモードが生成した変更とテストをレビューする。

次は、[Playwright MCP サーバーで機能をテスト][next-lesson]し、プルリクエストを作成しましょう。

### 発展演習 – ページネーションを実装する

ゲームの一覧が増えると、ページネーションを有効にする必要が出てきます。この演習で学んだスキルを使って、サイトにページネーションを実装するよう Copilot に依頼してみましょう。コードについては、次の点を考慮してください。

- 既存の指示ファイルを使用するなど、既存のベストプラクティスに従う。
- ページネーションをどう実装したいかを考える。ユーザーがページサイズを選択できるようにするか、固定にするか。
- プロンプトを作成するときは、希望する実装を Copilot が作成するために必要なガイダンスを提供する。
- GitHub Copilot と反復し、変更を依頼したりコンテキストを提供したりする必要が生じる場合がある。これは Copilot を使うときの通常の流れです。

## リソース

- [Copilot の ask、edit、agent モード: それぞれの機能と使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
