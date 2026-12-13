---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを行う必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストが確実に届くようにする必要があります。特定のコンテキストを Copilot と共有する方法はいくつかあります。その中でも重要なのが、コード生成に関するガイダンスを提供するための[指示ファイル][instruction-files]です。

この演習では、次のことを行います。

- リポジトリのカスタム指示と、パスを指定した指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot にどのように届くかを確認する。
- *現在の*指示がある状態で、フィルター用の最初のデータスライス (パブリッシャーのヘルパー) を生成する。
- `.github/copilot-instructions.md` に、リポジトリ全体に適用される新しい標準を追加する。
- 同じプロンプトを再実行し、生成されたコードが新しい標準に従う様子を確認する。
- 指示の更新とフィルターのスライスを `main` にコミットし、次の演習で Copilot が更新後のガイダンスを使えるようにする。

> [!CAUTION]
> 生成されたコードが、設定した標準の一部から外れる場合があります。Copilot は非決定的です。この演習の目的は、指示を更新した後の動作の*傾向*の変化を確認することであり、出力を一字一句一致させることではありません。

## 指示ファイル

### シナリオ

優れた開発チームの例にもれず、Tailspin Toys には開発手法に関するガイドラインと要件があります。たとえば次のようなものです。

- データ層には常に単体テストが必要である。
- UI はダークモードで、モダンな印象にする。
- ドキュメントは TSDoc ドキュメントコメントの形式でコードに追加する。
- 各ファイルの先頭に、そのファイルの役割を説明するコメントブロックを追加する。

指示ファイルを使うことで、Copilot が、強調されたこれらの手法に沿ってタスクを実行するための適切な情報を確実に持てるようにします。

### カスタム指示

カスタム指示を使うと、Copilot にコンテキストや好みを伝えられ、コーディングスタイルや要件をより正確に理解させられます。これは強力な機能で、Copilot を方向付けて、より適切な提案やコードスニペットを得るのに役立ちます。好みのコーディング規約、ライブラリ、コードに含めたいコメントの種類まで指定できます。リポジトリ全体向けの指示も、タスクレベルのコンテキストとして特定の種類のファイル向けの指示も作成できます。

指示ファイルには 2 つの種類があります。

- `.github/copilot-instructions.md`: リポジトリに対する**すべての**リクエストで Copilot に送られる、単一の指示ファイルです。このファイルには、プロジェクトレベルの情報、つまり Copilot に送られるほとんどのチャットや CLI のリクエストに関連するコンテキストを記載します。使用している技術スタック、構築しているものの概要、ベストプラクティス、その他の全体的なガイダンスなどです。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイルの種類向けに作成できるファイルです。特定の言語 (TypeScript や Astro など) のガイドラインや、UI コンポーネントや新しい単体テストの作成といったタスク向けのガイドラインを提供できます。

> [!NOTE]
> IDE で作業する場合、指示ファイルは Copilot Chat でのコード生成にのみ使用され、コード補完や次の編集の提案には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot クラウドエージェントは、コードを生成するときに、リポジトリレベルのファイルと `*.instructions.md` ファイル (`applyTo` フロントマター付き) の両方を使用します。
>
> さらに Copilot は、AGENTS.md や CLAUDE.md ファイルなど、[ほかの標準を使用した指示ファイルにも対応しています][custom-instructions-support]。

### 指示ファイルを管理するためのベストプラクティス

指示ファイルの作成に関する詳細な説明は、このワークショップの範囲外です。ただし、サンプルプロジェクトで提供されている例は、代表的なアプローチを示しています。大まかには次のとおりです。

- `copilot-instructions.md` の指示は、構築しているものの説明、プロジェクトの構造、全体のコーディング標準など、プロジェクトレベルのガイダンスに絞ります。
- `*.instructions.md` ファイルを使って、ファイルの種類 (単体テスト、Astro コンポーネント、データ層) や特定のタスク向けの具体的な指示を提供します。
- 自然言語を使います。ガイダンスは明確にします。コードがどうあるべきか (またどうあるべきでないか) の例を示します。

AI の使い方に唯一の方法がないのと同様に、指示ファイルの作成にも唯一の方法はありません。試行錯誤を通じて、自分のプロジェクトに最適な方法が見つかります。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトには、充実した指示ファイルのコレクションが必要です。このプロジェクトのファイルを見ていくと、[UI の更新][ui-instructions]や [Astro][astro-instructions] をはじめ、さまざまな種類のタスク向けのファイルがあることに気付くでしょう。
>
> Copilot に指示ファイルの生成を任せることもできます。この方法は環境ごとに異なります (たとえば、VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init`)。使用している環境のレッスンで、関連する箇所に説明があります。
>
> テンプレートや出発点をお探しですか。指示ファイル、カスタムエージェント、その他のリソースが豊富にある [awesome-copilot][awesome-copilot] リポジトリを見てみましょう。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに含まれる指示ファイルを読んでみましょう。中心となる `copilot-instructions.md` が 1 つと、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. ファイルを確認し、プロジェクトの簡単な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下にある、入れ子になった **GitHub Actions Workflows** のガイダンスにも注目します。これらは、Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて、中を見てみます。Astro ファイル、Drizzle データ層、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドに注目してください。これは、指示を適用するファイルを決定する glob (リポジトリのルートからの相対パス) を設定します。ここでは、任意の TypeScript テストファイル (たとえば `**/*.test.ts` に一致するもの) が対象になります。
5. このプロジェクトの単体テストを作成するための具体的な指示を確認します。
6. 最後に、`.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。ほかの指示ファイル (`unit-tests.instructions.md` など) や、プロジェクト内の既存ファイルへのリンクに注目してください。これにより、大きな指示セットを小さな再利用可能なファイルに分割し、コード生成時に従うべき例を Copilot に示せます。(そこでのパスは、リポジトリのルートではなく、指示ファイルからの相対パスです。)

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションには、プロジェクトのコーディング標準が記載されていますが、コード内ドキュメントはまだ必須になっていません。次の手順で、TSDoc ドキュメントコメントとファイルコメントヘッダーのルールを追加します。

## 変更用のブランチを作成する

ベストプラクティスに従い、変更用のブランチを作成しましょう。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する*前*に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、Codespace に戻り、Copilot Chat パネルを開いて、**New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習ごとに異なります。重要な場合は、各手順で説明します。

カスタム指示の効果を確認するため、まず現在の指示ファイルがある状態でプロンプトを送信します。後で指示を更新し、同じプロンプトを再送信して違いを確認します。

1. 前の演習から開いたままのエディタータブをすべて閉じて、Copilot が必要なコンテキストだけを取得するようにします。
2. `src/lib/publishers.ts` を開き、ヘルパーを配置する場所を Copilot に伝えます。
3. Chat ビューのエージェントのドロップダウンから **Agent** を選択し、Copilot がファイルの変更を適用できるようにします。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを探索してコードの更新を適用します。多くの場合、ヘルパーファイルとそのテストにまたがります。
6. 提案されたヘルパーが、`db` クライアントを第 1 引数に取り、型付けされたパブリッシャーの配列を返す、型付きの関数になっていることに注目してください。これは、`.github/instructions/drizzle.instructions.md` (`src/lib/*.ts` に適用) のデータ層の規約によるものです。
7. 提案されたコードに、TSDoc ドキュメントコメントとファイルレベルのコメントヘッダーが**ない**ことに注目してください。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくてもドキュメントコメントを追加する場合があります。その場合でも問題ありません。指示の更新後に*一貫性*が向上することが重要なポイントです。

## リポジトリの新しい標準を追加する

前述のとおり、`.github/copilot-instructions.md` は、プロジェクトレベルの情報を Copilot に提供するためのものです。リポジトリのコーディング標準を記載して、コードの提案を改善しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクションを探します。27 行目付近にあるはずです。プロジェクトのコーディング標準が記載されている一方で、コード内ドキュメントに関するルールがまだないことに注目してください。生成されたヘルパーにドキュメントコメントがなかったのは、これが理由です。
3. 既存の標準のすぐ下に次の Markdown を追加して、ファイルコメントヘッダーと TSDoc ドキュメントコメントを追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たように、指示ファイルは、全体のガイダンス用にリポジトリレベル (`.github/copilot-instructions.md`) で作成することも、特定の言語、ファイルの種類、タスク向けに `*.instructions.md` ファイルとして作成することもできます。リポジトリレベルのファイルは、今追加したドキュメントコメントのルールのような、プロジェクト全体の標準に適した場所です。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択してバッファーをクリアします。
2. `src/lib/publishers.ts` をもう一度クリックして、Copilot が適切なファイルに焦点を当てるようにします。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックが追加されていることに注目してください。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc コメントが含まれるようになったことに注目してください。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Copilot を方向付けて新しいプロジェクト標準に従わせ、次の演習で構築する実際のコードに適用しました。

## 指示をコミットしてブランチをプッシュする

指示ファイルはリポジトリ内の他のアセットと同じで、他の項目と同じソース管理の方法で管理します。それでは、コミットしてブランチをリポジトリにプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルウィンドウを開きます。
2. ターミナルで、次のコマンドを実行し、指示の更新とヘルパーの変更が存在することを確認します。

   ```bash
   git status
   ```

3. ターミナルで、指示の更新と、ヘルパーの基盤のために Copilot が変更したすべてのファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ターミナルで、ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたので、プルリクエストを作成し、バックログにあるドキュメント標準の Issue に関連付けます。手動でもできますが、プロジェクトにすでに接続されている GitHub ツールを使って、Copilot が代わりに行えます。Copilot に、Issue を見つけ、その Issue をクローズするプルリクエストを作成し、マージするよう依頼しましょう。

> [!NOTE]
> これは、Copilot があなたの代わりに GitHub 上で操作を行う最初の演習です。プロジェクトテンプレートはすでに GitHub のツールをワークスペースに接続しているため、セットアップは不要です。Copilot が初めてツールを使うときに、VS Code が GitHub へのサインインを求める場合があります。表示される手順に従って許可してください。この接続の仕組み (Model Context Protocol) は、後の演習で学びます。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェントピッカーで **Agent** が選択されていることを確認します。
3. 指示ファイルの更新に関連する Issue を見つけ、現在のブランチから、指示の更新と新しいパブリッシャーのヘルパーの基盤の両方を説明するプルリクエストを作成するよう、Copilot に依頼します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue の検索とプルリクエストの作成を始めます。
5. Copilot があなたの代わりに GitHub の操作を実行することを **Allow** するよう求められたら、コマンドを確認し、適切であれば **Allow** を選択します。
6. プルリクエストが作成されたら、次のプロンプトを使って、プルリクエストのマージと、ブランチを main に戻すことを Copilot に依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot があなたの代わりに GitHub の操作とシェルコマンドを実行することを **Allow** するよう求められたら、コマンドを確認し、適切であれば **Allow** を選択します。

GitHub Copilot の助けを借りて、プルリクエストの作成とマージが完了しました。

## まとめと次のステップ

このプロジェクトで Copilot が指示ファイルからコンテキストを取得する仕組みを確認した後、VS Code の Copilot Chat を使って、次のことを行いました。

- コード生成のプロンプトを送信し、*既存の*指示がある状態で Copilot が生成するものを確認した。
- `.github/copilot-instructions.md` に、リポジトリ全体に適用される新しい標準を追加した。
- 同じプロンプトを再実行し、提案されたコードが新しい標準に従う様子を確認した。
- 指示の更新とヘルパーの基盤を `main` にコミットし、次の演習で活用できるようにした。

次は、Copilot がコードベース全体に新機能を追加する[エージェントモード][next-lesson]で、これらの指示を実際に活用します。

## リソース

- [GitHub Copilot カスタマイズ用の指示ファイル][instruction-files]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示をより良く書くための 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルやその他のリソースのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
