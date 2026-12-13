---
title: "第 1 课 - 安装 GitHub Copilot CLI"
description: "在 Codespace 中安装并验证 Copilot CLI，熟悉环境，并找到预置的筛选议题。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

[GitHub Copilot CLI][about-copilot-cli] 是一个功能强大的智能体式编码助手，可在终端中运行，让你通过命令行探索代码库、生成代码、运行命令并与外部工具交互。它可以帮助分担任务、请求更改，并让你保持专注。第一步自然是安装这个工具，好在可以使用已经熟悉的工具来完成。

本课将介绍如何：

- 使用 npm 安装 GitHub Copilot CLI。
- 使用 GitHub 账户完成身份验证。
- 信任工作坊存储库，并尝试一次简短的对话。
- 通过内置的 GitHub MCP 服务器找到筛选议题。

## 场景

团队开始使用 AI 智能体处理不断增长的待办事项。Copilot CLI 将这种能力带入终端，而终端本就是许多开发人员的主要工作环境。本课将完成安装和身份验证，为工作坊后续部分的使用做好准备。

## 安装 Copilot CLI

可以通过 [npm][install-cli]、WinGet 和 Homebrew 安装 Copilot CLI。由于 GitHub Codespaces 已预装 Node.js，这里使用 npm。

1. 返回 Codespace 并打开终端。
2. 确认 Node.js 已安装，并满足版本要求：

   ```bash
   node --version
   ```

   应看到版本 24 或更高。

3. 全局安装 Copilot CLI：

   ```bash
   npm install -g @github/copilot
   ```

4. 验证安装：

   ```bash
   copilot --version
   ```

   应看到显示的版本号。

## 使用 GitHub 完成身份验证

首次启动时，Copilot CLI 会提示使用 GitHub 账户完成身份验证。

1. 启动 Copilot CLI：

   ```bash
   copilot
   ```

2. 如果出现提示，按照设备代码说明完成身份验证，并授权 Copilot CLI。
3. Copilot CLI 会显示以下提示：

   ```plaintext
   Copilot can read files in this folder and, with your permission, edit them or run code and shell commands. It will remember your permissions for the rest of this session.

   Do you trust the files in this folder?
   ```

4. 确认路径是 Tailspin Toys 存储库，然后选择 **Yes, and remember this folder for future sessions** 以表示信任。

> [!NOTE]
> 在 Codespace 中，可能已经通过 GitHub 会话完成身份验证。如果 Copilot CLI 启动时没有提示验证，就表示可以直接使用。

## 熟悉环境

在常规 shell 提示符下输入的命令会直接在 Codespace 中运行。Copilot CLI 启动后，自然语言会发送给智能体，斜杠命令则用于控制对话。

1. 输入 `/model`，使用方向键选择 **Auto**，按 <kbd>Enter</kbd>，然后再按一次 <kbd>Enter</kbd> 确认。
2. 输入 `/help` 查看已安装版本中可用的命令，然后按 <kbd>Esc</kbd> 关闭帮助屏幕。
3. 向 Copilot 提一个简单问题，确认一切正常：

   ```plaintext
   What are the key files in this project?
   ```

4. 阅读响应，并留意 Copilot 在回答前如何探索存储库。
5. 输入 `/mcp list`，确认内置的 GitHub MCP 服务器可用。
6. 让 Copilot 找到筛选议题：

   ```plaintext
   Using GitHub MCP, find the issue in this repository titled "Allow users to filter games by category and publisher." Give me its URL and a short summary. Don't change anything.
   ```

7. 打开该 URL 并阅读议题。完成第一次快速更改后，你将用到它。

> [!TIP]
> 常规的 Copilot CLI 会话在终端中当前检出的分支上工作，不会自动创建工作树。每次更改前，你都需要创建功能分支。

## 使用工作坊快捷方式

Copilot CLI 在使用已授权权限之外的工具时，通常会先征求意见。在本工作坊中，你将使用 `--yolo` 重新启动它。这是经用户批准的快捷方式，可在 Codespace 内去除这些批准提示，让你专注于练习。

> [!CAUTION]
> `--yolo` 会启用完全自动权限（`--allow-all-tools`、`--allow-all-paths` 和 `--allow-all-urls`）。仅在 Codespace 或虚拟机等隔离环境中使用，切勿将其设为日常开发的默认别名。详情请参阅[允许和拒绝使用工具][allow-all-warning]。

在本工作坊中，`--enable-all-github-mcp-tools` 会启用读写 GitHub MCP 工具，后续课程将用它处理议题和拉取请求。Codespace 限制了对本地计算机的访问，但经过身份验证的 GitHub 资源仍是真实的。发布或合并更改前，请先审查。

1. 使用 `/exit` 退出 Copilot CLI。
2. 从存储库根目录重新启动：

   ```bash
   copilot --yolo --enable-all-github-mcp-tools
   ```

3. 再就项目提一个简单问题，确认对话正常，然后使用 `/exit` 退出。

Copilot 会自动保存对话。之后在更改指令或添加智能体后，你将使用 `copilot --resume` 返回同一个功能对话和分支。

## 总结与后续步骤

恭喜！本课中，你：

- 使用 npm 安装了 GitHub Copilot CLI。
- 使用 GitHub 账户完成了身份验证。
- 信任了工作坊存储库，并尝试了一次简短的对话。
- 通过内置的 GitHub MCP 服务器找到了筛选议题。

接下来，你将[开始第一次专注的更改][next-lesson]，并使用 Copilot CLI 在游戏卡片上显示星级评分。

## 资源

- [安装 GitHub Copilot CLI][install-cli]
- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-add-star-rating/
[install-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[allow-all-warning]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli#allowing-and-denying-tool-use
