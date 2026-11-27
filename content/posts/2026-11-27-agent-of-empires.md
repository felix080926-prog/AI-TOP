---
title: "同时跑多个 AI Agent，一个面板全接管"
date: 2026-11-27
draft: false
categories: ["AI Agent"]
tags: ["AI Agent"]
cover:
    image: "covers/2026-11-27.webp"
    hiddenInList: false
---

现在的开发日常里，同时开着两三个 AI 编程 Agent 已经不算稀奇：一个 Claude Code 在改后端，一个 Codex 在补测试，还有一个 Gemini CLI 在查文档。真正的麻烦不在能不能开，而在开起来之后——每个 Agent 各占一个终端窗口，来回切换，SSH 一断全部前功尽弃，想在手机上瞄一眼进度更是无从谈起。

agent-of-empires/agent-of-empires（简称 AoE）正是冲着这个场景做的：一个面向 AI 编程 Agent 的会话管理器，把 Claude Code、OpenCode、Codex CLI、Gemini CLI、Copilot CLI、Mistral Vibe、Pi.dev、Factory Droid Coding 这些工具统一放进独立会话，再从一个 TUI 或浏览器集中盯住。

**项目地址：**https://github.com/agent-of-empires/agent-of-empires

![Agent of Empires 终端界面演示](https://raw.githubusercontent.com/agent-of-empires/agent-of-empires/HEAD/docs/assets/demo.gif)

它的底层是 tmux，这一点决定了核心体验：每个 Agent 跑在自己的 tmux 会话里，所以关掉 TUI、断开 SSH、甚至终端崩溃，Agent 都还在后台继续跑，重新执行 `aoe`，一切还在原位。AoE 的价值在于 tmux 之上多了一层「Agent 感知」——它能识别每个会话当前的状态（运行中、等待输入、已结束），在需要确认时发出通知，并直接呈现每个会话产出的代码 diff。

## 多端协同与隔离

第二个亮点是多端和隔离。同一批会话，既能在终端 TUI 里操作，也能通过 `aoe serve` 起一个 Web 控制台：桌面浏览器上是完整的仪表盘、终端与 diff 视图，手机上则是专门适配过的结构化视图，通勤路上也能处理 Agent 抛出的确认请求。

![Web 控制台](https://raw.githubusercontent.com/agent-of-empires/agent-of-empires/HEAD/docs/assets/web/dashboard.png)

隔离方面，它支持 git worktree，让同一个仓库的不同分支并行开工、互不干扰；需要更强隔离时，可以挂上 Docker、Podman 或 Apple Containers 跑沙箱。多仓库工作区、repo hooks、自定义 Agent 命令这些也都有。

![手机上查看结构化视图](https://raw.githubusercontent.com/agent-of-empires/agent-of-empires/HEAD/docs/assets/web-mobile.gif)

## 装起来只要几步

Linux 和 macOS 上，先确保有 tmux，然后用 Homebrew 一行装上：

```bash
brew install aoe
# 或者
curl -fsSL https://raw.githubusercontent.com/agent-of-empires/agent-of-empires/main/scripts/install.sh | bash
```

装完之后三条命令就能上手：

```bash
aoe                      # 打开 TUI
aoe add --cmd claude     # 新建一个跑 Claude Code 的会话
aoe serve                # 起 Web 控制台
```

Windows 用户需要通过 WSL2，因为 AoE 依赖 tmux 和 POSIX 的进程处理。

## 适合谁

AoE 目前由 Mozilla.ai 支持，采用 MIT 协议，从 2026 年初开源至今迭代稳定，基本每六天一个版本。它更适合同时使用两个以上 AI 编程 Agent、或者经常需要远程和手机查看进度的开发者；如果只用单一 Agent、且几乎不离开电脑，原生工具本身可能就够了。从 4957 Star、单日涨 797 的势头看，多 Agent 并行正在从少数人的玩法变成日常配置。
