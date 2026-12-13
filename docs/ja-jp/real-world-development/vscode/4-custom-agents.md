---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフロー内の特定のタスクやドメインに合わせた、専門的な AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーにある Markdown ファイルでエージェントを定義することで、特定の種類の作業をより効果的に行えるよう導く、焦点を絞った指示、ベストプラクティス、コーディングパターン、ドメイン固有の知識を Copilot に提供できます。チームは、自分たちの専門知識を再利用可能なエージェントとして体系化できます。たとえば、[WCAG][wcag] への準拠を徹底するアクセシビリティエージェント、セキュアコーディングの実践に従うセキュリティエージェント、一貫したテストパターンを維持するテストエージェントなどです。

カスタムエージェントは、プロジェクトの `.github/agents` フォルダー、またはグローバルに `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML フロントマターがあり、その後に、エージェントの動作、専門知識、指示を定義する Markdown のプロンプトが続きます。

### カスタムエージェントとエージェントスキルの比較

カスタムエージェントと[エージェントスキル][agent-skills-concept]には、論理的に重なる部分があります。どちらも主に Markdown ファイルで定義され、AI に操作の実行方法を伝えます。最も分かりやすい区別は、**カスタムエージェント**は作業者であり、**スキル**は道具である、ということです。

カスタムエージェントは独自のコンテキストウィンドウを持ち、作業の一部としてスキル (そして他のエージェントも) を組み合わせて動かすように作られています。このラボでは、アクセシビリティのカスタムエージェントが、アクセシビリティのガイドラインに沿ってサイトをレビューして更新します。その作業の一環として、プルリクエストのワークフローのスキルや、テストを実行して管理するスキルなどを呼び出せます。

> [!NOTE]
> カスタムエージェントの作成に、唯一の「正しい」方法はありません。AI に関するあらゆることと同様に、テストと反復を重ねて、自分の環境とシナリオに合う方法を見つけてください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディングプラットフォームを利用できるようにすることに取り組んでいます。最近のユーザーからのフィードバックで、現在のダークテーマは、テキストと背景色のコントラストが不十分で読みにくいと感じるユーザーがいることが分かりました。このアクセシビリティの問題に対処するため、デザインチームは、ユーザーがオンとオフを切り替えられる高コントラストモードの実装を依頼しました。

アクセシビリティは重要なので、できるだけ早く実装したいと考えています。カスタムエージェントを使って、この機能を生成します。

この演習では、次のことを行います。

- 既存のアクセシビリティ用カスタムエージェントを確認する。
- Copilot Chat でアクセシビリティエージェントを使って、高コントラストモードを実装する。

## アクセシビリティ用カスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントは、すでに作成されています。内容を確認して、Copilot をどのように導くかを理解しましょう。

Codespace に戻り、ターミナルを開いて、アクセシビリティの作業用に `main` から新しいブランチに切り替えます (演習 3 のフィルターの PR は別に保ちます)。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML フロントマターに注目します。

> [!CAUTION]
> `name` と `description` を含むフロントマターは、カスタムエージェントに必須です。

3. その後、次の内容を強調している以降のセクションを読んで確認します。
   - アクセシブルな Web サイトのコードを生成する際の主な責務。
   - アクセシビリティのベストプラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴と間違いの一覧。

## Copilot Chat でカスタムエージェントを使う

VS Code は、`.github/agents` で定義されたすべてのカスタムエージェントを、Copilot Chat ビューの下部にあるエージェントのドロップダウンに表示します。カスタムエージェントを選択すると、チャットセッションをそのエージェントの指示とツールに限定できます。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、Codespace に戻り、Copilot Chat パネルを開いて、**New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習ごとに異なります。重要な場合は、各手順で説明します。

1. **Agent** が選択されていない場合は、Chat ビューのエージェントのドロップダウンから **Agent** を選択します。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. チャットビューの下部にあるエージェントのドロップダウンを選択します (アクティブなエージェントが表示されます。既定では **default** です)。
3. 利用可能なエージェントの一覧から **Accessibility agent** を選択します。
4. アクセシビリティエージェントに次のプロンプトを送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat が作業を始めます。コードベースを探索し、変更を提案し、プロジェクトのファイルに編集を適用します。各編集は、ファイルパスとレビューできる差分とともに、チャット内にインラインで表示されます。
6. 編集が反映されると、**Files changed** インジケーターが更新され、エージェントが変更した作業セットを確認できます。

> [!NOTE]
> この処理には数分かかる可能性があります。Copilot はリポジトリに実際の変更を加えており、作業中に Astro コンポーネント、CSS、関連するテストなどの既存のファイルを編集します。

進行中のこの作業は、次の演習でレビューし、方向付けします。

## まとめと次のステップ

このレッスンでは、GitHub Copilot の[カスタムエージェント][custom-agents]、つまり特定のタスクやドメインに合わせた専門的な AI アシスタントについて確認しました。カスタムエージェントを使うと、チームの専門知識や標準を再利用可能なエージェントとして体系化し、特定の種類の作業をより効果的に行うよう Copilot を導けます。

次の概念を確認しました。

- カスタムエージェントの定義方法。
- Copilot Chat のエージェントモードでカスタムエージェントを使う方法。

次は、[エージェントの作業を監視し、方向付け][next-lesson]します。変更が行われるそばからレビューし、同じセッションにライトモードのトグルを追加します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDE でカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタムエージェント][custom-agents-vscode]
- [カスタムエージェントの構成][custom-agents-config]
- [awesome-copilot のカスタムエージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
