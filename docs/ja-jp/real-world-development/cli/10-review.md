---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加のリソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

一連の Tailspin Toys のワークフローで、GitHub Copilot CLI を使いました。次の作業を行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトを調べ、用意されていたフィルター機能の Issue を見つけた。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージした。
- フィルター機能の Issue から開始し、Plan モードでアプローチを定義し、Autopilot モードで構築して、Interactive モードでレビューした。
- カスタム指示でエージェントをガイドし、既存の `quality-checks` スキルをカスタマイズして、単体テスト、lint、型チェックの実行に使った。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルター機能を確認した。
- 品質保証 (QA) カスタムエージェントを作成して選択し、要件、カバレッジ、スキルの結果、ブラウザーでの証拠を評価した。
- フィルター機能の変更全体をレビューし、フィルター機能の PR に対して Agent Merge を許可した。
- コンテキスト、モデル、共有、任意のクラウドへの委任に使うスラッシュコマンドを確認した。

## 完成した成果

このワークショップには 2 つの PR のマイルストーンがあり、それぞれ更新済みの `main` から作成した別のブランチで進めます。

1. **星評価:** 既存の `starRating` と、評価がないことを示す明示的な状態をゲームカードに表示する。
2. **フィルター機能と品質ワークフロー:** フィルター機能を実装し、指示を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成して、関連するテストを含める。

フィルター機能の計画から PR の作成まで、同じ会話とブランチを使いました。ワークショップを円滑に進めるため、その作業を 1 つの PR にまとめました。

## さまざまな検証方法

コードは、自動テスト、自分でのブラウザー確認、MCP を通じた Copilot によるブラウザーでの調査という複数の方法で確認しました。`quality-checks` スキルは、単体テスト、lint、型チェックを実行し、新しい形式で報告しました。QA は、PR の前に、これらの結果を要件とテストカバレッジのレビューと組み合わせました。

追加するテストは、実際の不足を埋めるものにします。新しいテストが不要な QA の実行結果も、正しい場合があります。マージを許可する前にコードと証拠をレビューし、変更後は影響を受ける証拠を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールが、作業の質を左右します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを構成しました。これらのカスタマイズは会話をまたいで再利用し、チームのニーズに合わせて調整してください。指示は標準を定め、スキルは繰り返し実行するタスクを記述し、カスタムエージェントは専門家の役割を定義し、MCP サーバーは外部ツールを接続します。エージェントの要約だけでなく、実際の変更とツールの結果をレビューしてください。

**モードとモデル**はタスクに合わせて選びます。構築前にアプローチを検討するには **Plan**、焦点を絞った変更で操作に関わり続けるには **Interactive**、範囲の明確なタスクには **Autopilot** を使います。日常的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選びます。

コンテキストは、基盤と同じくらい重要です。何を、なぜ、どのように構築したいのかを明確に伝えると、出力が大きく変わります。

## さらに探求する

中核となるワークフローは一通り学びました。ほかにも、試す価値のある CLI の機能があります。

- `/review` で、コードレビューエージェントに変更の分析を依頼する。
- `/rubber-duck` で、問題を話しながら整理し、別の視点を得る。
- `/fleet` で、独立したサブタスクを並列に実行する。
- `/worktree` で、別のタスクを分離する。
- `/delegate` で、タスクを Copilot cloud agent に送信する。

## 次のステップ

どのツールも、使い続けることが上達への近道です。本番のコードにも、趣味のコードにも、何年も前から考えていたのに作れていない小さなアプリにも使ってみてください。学んだことをチームと共有し、チームの学びからも学びましょう。そしてこれまでと同様に、ドキュメントも参照してください。

ターミナルから Tailspin Toys を拡張したい場合は、任意の [Foundry Backer Concierge シリーズ][foundry]に進んでください。ほかの環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]をご覧ください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
