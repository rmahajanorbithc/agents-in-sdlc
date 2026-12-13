---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュコマンド"
description: "コンテキストの管理、モデルの選択、セッションの共有、任意のクラウドへの委任に使うスラッシュコマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

優れた CLI ツールと同様に、GitHub Copilot CLI には多くのスラッシュコマンドが用意されています。これらのコマンドは、高度な機能、内部で何が起きているかに関する情報、追加の設定オプションを提供します。すでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` などのコマンドを使いました。ここでは、ほかにも役立つコマンドをいくつか確認します。

このレッスンでは、次の内容を学習します。

- `/context` と `/compact` を使って、Copilot が会話のコンテキストを管理する仕組みを確認する。
- `/model` を使って、利用可能なモデルを確認する。
- `/share` でセッションをエクスポートまたは共有する方法を学ぶ。
- 並列作業、worktree、cloud agent への委任に使う任意のコマンドを確認する。

## シナリオ

中核となる CLI のワークフローは完了しました。ここからは追加機能として、コンテキストの管理、モデルの切り替え、セッションの共有、そして任意で [Copilot cloud agent][about-cloud-agent] への作業の委任を見ていきます。

## Copilot CLI のコンテキストを確認する

より大きなタスクや複雑なタスクに取り組むと、モデルの最大コンテキストウィンドウに近づくことがあります。Copilot CLI は必要に応じて会話を自動的に圧縮します。スラッシュコマンドを使えば、自分で状態を確認したり、圧縮したりすることもできます。

1. Codespace に戻り、Copilot CLI が開いていない場合は、リポジトリのルートから起動します。
2. 次のコマンドを入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、そしてシステム指示、ツール、メッセージ、空き領域にコンテキストがどのように配分されているかを確認します。
4. 会話を圧縮します。

   ```plaintext
   /compact
   ```

5. もう一度 `/context` を入力して、結果を比較します。会話がすでに小さい場合は、大きな変化がないことがあります。

> [!NOTE]
> Copilot CLI は、ウィンドウがいっぱいになると、コンテキストを自動的に圧縮します。タイミングを自分で決めたい場合は、`/compact` を使います。無関係なタスクに切り替えて、新しい会話から始めたい場合は、`/clear` または `/new` を使います。

## モデルを選択する

モデルにはそれぞれ異なる強みがあり、開発者によって好みも異なります。Copilot CLI では、使用したいモデルの一覧表示と選択ができます。

1. 次のコマンドを入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用状況の情報を確認します。
3. 現在のモデルのままにするか、別のモデルを選択します。一覧を閉じるには、<kbd>Esc</kbd> を押します。

## セッションを共有する

チームで協力し、学びを共有し合うことは、全員の AI ツールの使い方の改善につながります。`/share` コマンドを使うと、セッションを Markdown または HTML ファイルにエクスポートしたり、共有可能なリンクを作成したり、GitHub gist として公開したりできます。

1. `/help` を入力し、インストールされているバージョンの `/share` のオプションを確認します。
2. このセッションを共有する場合は、目的に合った出力先を選びます。たとえば、ローカルの Markdown ファイルにエクスポートするには `/share file` を使います。
3. 誰かに送信したり公開したりする前に、エクスポートした内容を確認します。セッションのエクスポートには、プロンプト、応答、プロジェクトの詳細が含まれる場合があります。

リンクや gist の公開は任意です。チームが共有する意図のないリポジトリや会話の内容は公開しないでください。

## 任意: 並列実行や委任でスケールアウトする

ワークショップの中心部分は完了しました。Copilot CLI には、より大きなタスク向けのコマンドもあります。

- `/fleet` は、独立したサブタスクをサブエージェントに分担させ、並列で実行できます。
- `/worktree` は、別のタスク用に分離された Git worktree を作成できます。
- `/delegate` は、タスクを Copilot cloud agent に送信できます。cloud agent は非同期で作業し、プルリクエストを開く場合があります。

これらのコマンドは、追加の worktree やリモートでの作業が発生する可能性があるため、任意です。試す前に、新しく範囲の明確なタスクを開始し、結果は通常のワークフローでレビューしてください。非同期エージェントの作業をさらに深く知りたい場合は、[cloud agent のワークショップ][cloud-workshop]に進んでください。

## まとめと次のステップ

Copilot CLI でスラッシュコマンドを使うと、設定の変更、セッションの共有、内部状態の確認ができます。このレッスンでは、次の作業を行いました。

- `/context` と `/compact` を使って、Copilot が会話のコンテキストを管理する仕組みを確認した。
- `/model` を使って、利用可能なモデルを確認した。
- `/share` でセッションをエクスポートまたは共有する方法を学んだ。
- 並列作業、worktree、cloud agent への委任に使う任意のコマンドを確認した。

利用できるスラッシュコマンドはほかにもあり、Copilot CLI にはまだ多くの機能があります。最後に[ここまでに学んだことを振り返り][next-lesson]、学習を続けるための次のステップを確認して締めくくりましょう。

## リソース

- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent について][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
