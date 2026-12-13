---
title: "レッスン 5 - quality-checks スキルのカスタマイズと使用"
description: "既存の quality-checks スキルを確認し、レポート形式をカスタマイズして、フィルター機能の検証に使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書く作業には、単にコードを書く以上のことが含まれます。これまでは、コードが動作することを手動で検証し、指示ファイルで標準に従わせてきました。では、テストや lint、そして継続的インテグレーション (CI) のそのほかの工程はどうでしょうか。

このようなタスクには、**エージェントスキル**が最適です。スキルは、こうした操作を正しく実行する方法を Copilot に理解させます。

このレッスンでは、次の内容を学習します。

- 既存の `quality-checks` スキルを確認する。
- 結果の形式をカスタマイズする。
- スキルを再読み込みして実行する。

## シナリオ

Tailspin Toys では、単体テスト、lint、型チェックに `quality-checks` スキルを使っています。チームは、結果を読みやすくするために、レポートを改善したいと考えています。

## 指示、スクリプト、リソース

エージェントスキルは、再利用可能なタスクの指示、実行可能なスクリプト、補助リソースをまとめたもので、エージェントが必要に応じて読み込みます。基本的には、スキル名のフォルダーに `SKILL.md` という Markdown ファイルを置いた構成です。この Markdown には、スキルを定義する名前と説明を含むフロントマター、スキルの概要、呼び出すタイミングのガイダンスを記載します。フォルダーには、スキルの呼び出し時に使うスクリプトなどのリソースを入れたサブフォルダーも置けます。

> [!NOTE]
> スキルに、追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` スキルは、プロジェクトの既存のコマンドを使うため、`SKILL.md` だけで構成されています。

スキルは、プロジェクトの `.github/skills` フォルダーに置くと、チームで共有して再利用できるリポジトリの資産になります。ユーザーのスキルフォルダー `~/.copilot/skills` に置くこともできます。

## スキルを確認する

Tailspin Toys のチームが、単体テスト、lint、型チェックを実行するために作成したスキル `quality-checks` を確認しましょう。

1. Codespace に戻ります。Codespaces のエディターで、`.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭の `name` と `description` を読みます。description は、スキルを呼び出すタイミングを Copilot が理解するのに役立ちます。
3. 指示を読み、テストと lint のプロセスを Copilot にどのように案内しているかを確認します。
4. このスキルには、まだ **Results output formatting** セクションがないことを確認します。

## 変更前にスキルを実行する

スキルは、Copilot CLI から直接呼び出すことも、自然言語で呼び出すこともできます。Copilot に、スキルの 3 つのチェックを実行するよう依頼しましょう。

1. Interactive モードのフィルター機能の会話に戻ります。
2. 次のプロンプトを使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されるレポートを確認します。

## レポートをカスタマイズする

実行した内容、成功したかどうか、そしてツールが実際に報告した内容が分かる、より良いレポートが欲しいところです。スキルを更新して、そのレポートを作成しましょう。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. ファイルの末尾に、次のセクションを追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルは自動的に保存されます。

## 更新したスキルを実行する

変更を加えたので、実際の動作を確認しましょう。Copilot CLI は、会話を再起動せずに、編集したスキルを再読み込みできます。

1. 次のコマンドを入力します。

   ```plaintext
   /skills reload
   ```

2. 先ほどとまったく同じプロンプトを使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されるレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存のエージェントスキルをカスタマイズして使用しました。このレッスンでは、次の作業を行いました。

- 単体テスト、lint、型チェックを行う `quality-checks` スキルを確認した。
- 結果の形式をカスタマイズした。
- スキルを再読み込みして実行した。

この変更は、フィルター機能とともに機能の PR に含まれます。次は、[Playwright MCP サーバーを使って][next-lesson]、Copilot がサイトを直接操作できるようにします。

## スキルのその他の例

これらのコミュニティの例は参考資料であり、追加のタスクではありません。

- [Agent Skills 仕様][skill-spec]
- [コントリビューションのワークフロー: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図とバンドルされたエクスポートスクリプト: `drawio`][drawio-example]
- [ブラウザーテスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
