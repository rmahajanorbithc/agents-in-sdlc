---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义功能以及更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你在一个连贯的 Tailspin Toys 工作流中使用了 GitHub Copilot CLI。你：

- 准备了 Codespace，安装了 Copilot CLI，探索了项目，并找到了预置的筛选议题。
- 添加了星级评分，在转发的浏览器中审查了结果，并手动合并了第一个拉取请求 (PR)。
- 从筛选议题开始，在 Plan 模式中确定方案，在 Autopilot 模式中构建，并在 Interactive 模式中审查。
- 使用自定义指令引导智能体，然后自定义现有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加了 Playwright 模型上下文协议 (MCP) 服务器，并用它在真实浏览器中探索筛选功能。
- 创建并选择了质量保证 (QA) 自定义智能体，用于评估需求、覆盖率、技能结果和浏览器证据。
- 审查了完整的筛选更改，并为筛选 PR 授权了 Agent Merge。
- 探索了用于上下文、模型、共享以及可选云端委托的斜杠命令。

## 你交付了什么

工作坊有两个 PR 里程碑，各自位于从更新后的 `main` 创建的独立分支上：

1. **星级评分：**在游戏卡片上显示现有的 `starRating`，并明确显示未评分状态。
2. **筛选和质量工作流：**实现筛选，更新指令并将其应用于功能，自定义 `quality-checks` 报告，创建 QA 配置文件，并包含相关测试。

从规划筛选到打开其 PR，你使用的是同一个对话和分支。我们把这些工作合并到一个 PR 中，以简化工作坊。

## 不同类型的验证

你通过多种方式检查了代码：自动化测试、自己在浏览器中检查，以及 Copilot 通过 MCP 在浏览器中探索。`quality-checks` 技能运行了单元测试、lint 和类型检查，并按你新定义的格式报告结果。在 PR 之前，QA 将这些结果与对需求和测试覆盖率的审查汇总在一起。

新增的测试应弥补真正的缺口；如果 QA 运行后不需要新增测试，这也可能是正确的。授权合并前应审查代码和证据，并在更改后刷新受影响的证据。

## 最佳实践

你为 Copilot 提供的上下文和工具会影响它的工作。在本工作坊中，你更新了指令，自定义了技能，创建了 QA 配置文件，并配置了 MCP 服务器。可以在多个对话中复用这些自定义功能，并随团队需求的变化调整它们。指令设定标准，技能描述可重复的任务，自定义智能体定义专门角色，MCP 服务器连接外部工具。应审查实际的更改和工具结果，而不只是智能体的摘要。

根据任务选择合适的**模式和模型**。使用 **Plan** 在构建前思考方案，使用 **Interactive** 在重点更改中保持参与，对范围明确的任务使用 **Autopilot**。例行编辑选择较快的模型，复杂工作选择能力更强的模型。

上下文与基础设施同样重要。清楚地描述要构建*什么*、*为什么*以及*如何*构建，会显著改变输出。

## 更多探索

你已涵盖核心工作流。还有一些值得了解的 CLI 功能：

- `/review`：让代码审查智能体分析更改。
- `/rubber-duck`：梳理问题并获得另一种视角。
- `/fleet`：并行编排相互独立的子任务。
- `/worktree`：隔离单独的任务。
- `/delegate`：将任务发送给 Copilot 云智能体。

## 后续步骤

提升任何工具使用水平的最佳方法就是持续使用。可以用于生产代码、业余项目，或是你多年来一直想做却没动手的小应用。与团队分享心得，也向他们学习。当然，也要持续查阅文档。

如果想从终端继续扩展 Tailspin Toys，请继续学习可选的 [Foundry Backer Concierge 系列][foundry]。如需对比其他环境，请探索 [VS Code 工作坊][vscode]、[GitHub Copilot app 工作坊][app]或 [Copilot 云智能体工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
