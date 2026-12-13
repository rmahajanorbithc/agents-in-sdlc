---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "探索存储库指令，添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，就应让 Copilot 获得相应指导。[指令文件][instruction-files]不仅描述需要*什么*代码，还描述代码应*如何*组织。既然已经构建了筛选功能，接下来将探索 Copilot 使用的指令，添加文档标准，并将其应用于你的代码。

本课将介绍如何：

- 了解存储库指令和路径范围的指令文件如何传达给智能体。
- 更新指令文件，确保遵循编码标准。
- 查看指令文件对代码的影响。

## 场景

与任何优秀的开发团队一样，Tailspin Toys 制定了一套开发实践的准则和要求，包括：

- 注释应说明意图和不显而易见的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 记录用途、参数和返回值，包括可注入的 `db` 参数（如有）。
- 可复用的 Astro 组件应记录其 `Props` 约定，相关代码变化时注释应保持最新。
- 保留现有的格式和 lint 指导。

通过指令文件，可以确保 Copilot 掌握正确的信息，按上述实践执行任务。

## 指令文件

自定义指令让你向 Copilot 提供上下文和偏好，帮助它更好地理解你的编码风格和需求。这项强大的功能可以引导 Copilot 给出更相关的建议和代码片段。你可以指定偏好的编码约定、库，甚至希望在代码中包含的注释类型。可以为整个存储库创建指令，也可以针对特定类型的文件创建任务级上下文。

指令文件有两种类型：

- `.github/copilot-instructions.md`：单个指令文件，随存储库的**每个**请求发送给 Copilot。该文件应包含与大多数请求相关的项目级信息。
- `.github/instructions/*.instructions.md` 文件：为特定语言、文件类型或任务提供准则。

> [!NOTE]
> 其他指令格式及其支持情况因环境而异。依赖特定格式前，请查阅[自定义指令支持参考][custom-instructions-support]。

## 探索本项目中的自定义指令文件

为方便上手，入门项目已包含一组指令文件。更改之前，先看看已有内容，以便了解其影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（而非终端）中，打开 `.github/copilot-instructions.md`。
3. 浏览该文件，留意其中对项目的简要说明和编码指导。这些指令适用于在此存储库中与 Copilot 的每次交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。注意其中包含针对 Astro 文件、Drizzle 数据层、测试等的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它设置了一个 glob，用于确定指令适用于哪些文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，注意其中指向其他指令文件和现有项目文件的链接。这样可以将较大的指令集拆分为更小的可复用文件，并让 Copilot 参考示例。

## 更新指令文件以符合团队准则

已有文件是个良好的开端，但仍有欠缺。修改核心的 `copilot-instructions.md` 文件，确保新生成的 TypeScript 添加 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中，找到标题为 **Code formatting guidance** 的部分，大约在第 35 行。
2. 将以下内容添加为该部分的最后一个项目符号：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 使用更新后的指导

Copilot CLI 在对话开始时加载存储库指令。保存更新后的指令后，先退出再恢复筛选对话，这样 Copilot 会以新的指导开始，同时保留功能上下文。

1. 如果筛选对话仍处于打开状态，输入 `/exit` 将其关闭。Copilot CLI 会自动保存对话。
2. 在 `game-filters-cli` 分支的存储库根目录中，恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，选择筛选对话，并确认已检出 `game-filters-cli` 分支。
3. 让 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`，阅读已更改的 TypeScript 文件。注意新生成的 TSDoc 注释，并确认它们准确地说明了代码。

## 总结与后续步骤

你已探索 Copilot CLI 如何从指令文件获取上下文，并将新标准应用到功能上。具体而言，你：

- 了解了存储库指令和路径范围的指令文件如何传达给智能体。
- 更新了指令文件，确保遵循编码标准。
- 查看了指令文件对代码的影响。

接下来，你将[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保一致地运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot：指令文件及其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
